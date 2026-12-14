.. _radius:

Servidor |RADIUS|
*****************
|RADIUS| es un protocolo de autenticación y autorización para acceso a la red,
muy utilizado en redes *wifi*, que utiliza para el establecimiento de las
conexiones el puerto 1812/\ |UDP|. Permite que cada solicitante acceda a la red
utilizando una pareja de credenciales (usuario/contraseña) propias.

En el caso que queremos resolver, tenemos tres agentes:

#. Una servidor *Debian* que actúa como servidor |RADIUS|, cuya implementación
   más extendida de código abierto es Freeradius_, La instalación, como es
   habitual cuando existe paquete, es sumamente sencilla::

      # apt install freeradius

   En este servidor deberán almacenarse las credenciales de todos aquellos a los
   que se permite el acceso a la red.

#. El :dfn:`solicitante`, que es el dispositivo inalámbrico que pide acceso a
   la red. Deberá disponer de unas credenciales válidas para poder acceder.

#. Un *punto de acceso* que actúa como :dfn:`autenticador` o |NAS|\ [#]_
   (:dfn:`servidor de acceso a la red`) u que es el que permite acceder a
   *solicitante* consultando con el servidor |RADIUS| sus credenciales. Actúa,
   pues.  como intermediario entre el *solicitante* y el servidor |RADIUS|.
   

.. image:: /guias/0226.seg/04.redes/files/radius.png

Para establecer un canal seguro de comunicación sobre el que discurra el
proceso de autenticación y autorización se utiliza |EAP|, que más que un
protocolo es un *framework* para crear protocolos concretos. Los más comunes
son |EAP|/|TLS|, que requiere autenticación con certificados tanto del lado del
servidor como del cliente, y |PEAP|, que sólo requiere certificado en la parte
del servidor.

.. seealso:: Para consultar los principales protocolos creados con |EAP| puede
   consultar `este artículo de Intel
   <https://www.intel.es/content/www/es/es/support/articles/000006999/wireless/legacy-intel-wireless-products.html>`_.

Configuración básica
====================
.. warning:: Antes de empezar la configuración es indispensable cerciorarse de
   que el nombre de la máquina (el que se obtiene con :ref:`hostname <hostname>`)
   es resoluble (p.e. porque se ha incluido en :file:`/etc/hosts`).

Toda la configuración se encuentra en el directorio :file:`/etc/freeradius/3.0/`
y es en él donde tenemos que empezarla. El archivo :file:`clients.conf` contiene
los *controladores de acceso* a los que se permite comunicar con el servidor
para retransmitir las credenciales. Ya tiene definido uno:

.. code-block:: docker

   client localhost {
      # [...]
      ipaddr = 127.0.0.1
      # [...]
      secret = testing123
   }

que nos permitirá :ref:`hacer comprobaciones más adelante <radius-check>`.
Lo interesante es que nos sirve de modelo para definir nuevos *autenticadores*:
basta con indicar qué dirección |IP| tiene y establecer una palabra secreta
arbitraria que habrá luego que trasladar a la configuración de éste:

.. code-block:: docker

   client linksys {
      ipaddr = 192.168.0.10
      secret = clavesecreta
   }

También es posible indicar una red completa:

.. code-block:: docker

   client pas {
      ipaddr = 192.168.0.0/24
      secret = clavesecreta
   }

La segunda parte de la configuración consiste en añadir las credenciales que
permitirán el acceso a los solicitantes. Es posible enumerarlas en el archivo
:file:`users` simplemente añadiendo una línea por credencial:

.. code-block:: none

   usuario1     Cleartext-Password := "contraseña1"
   usuario2     Cleartext-Password := "contraseña2"

pero para evitar el engorro de alterar el archivo, recurriremos a utilizar otro
*backend*. El más sencillo es una base de datos SQLite_, puesto que es probable
que nuestro servidor mínimo ya tenga soporte para ellas\ [#]_. esta opción
requiere habilitar el módulo::

   # cd /etc/freeradius/3.0/mods-enabled
   # ln -s ../mods-available/sql

y debe editarse este archivo para hacer algunos cambios:

.. code-block:: docker
   :emphasize-lines: 4, 5, 8

   sql {
      dialect = "sqlite"

      #driver = "rlm_sql_null"
      driver = "rlm_sql_${dialect}"

      sqlite {
         filename = "/var/cache/radius/users-sqlite.db"
         # [...]
      }

      # [...]
   }

Editado el archivo, es necesario preparar el directorio que albergará la
base de datos::

   # mkdir -m750 /var/cache/radius
   # chown freerad:freerad /var/cache/radius

pero no necesitamos crearla, porque el servidor lo hará por nosotros cuando lo
reiniciemos::

   # invoke-rc.d freeradius restart

aunque, obviamente, no habrá credenciales almacenadas. Para ello debemos
insertar registros en la tabla *radcheck*. Por ejemplo, esto::

   # echo "INSERT INTO radcheck VALUES (NULL, 'cliente', 'Cleartext-Password', ':=', 'nolasabes');" \
      | sqlite3 /var/cache/radius/users-sqlite.db

crea una credenciales *usuario/nolasabes*. Para comprobar que ha ido bien la
configuración basta con ejecutar :command:`radtest` (incluido en el paquete
:deb:`freeradius-tools`):

.. _radius-check:

.. code-block:: console
   :emphasize-lines: 2, 9

   # radtest cliente nolasabes localhost 10 testing123
   Sent Access-Request Id 39 from 0.0.0.0:51538 to 127.0.0.1:1812 length 82
           User-Name = "cliente"
           User-Password = "nolasabes"
           NAS-IP-Address = 127.0.1.1
           NAS-Port = 0
           Message-Authenticator = 0x00
           Cleartext-Password = "nolasabes"
   Received Access-Accept Id 39 from 127.0.0.1:1812 to 127.0.0.1:51538 length 20

La orden exige pasarle las credenciales (los dos primeros argumentos), el
servidor (*localhost* porque estamos haciendo una consulta local), un número de
puerto (que debe ser cualquier número entero positivo incluido el cero) y, por
último, la palabra secreta para conectar al servidor (y que ya vimos que de
forma predeterminada es *testing123* para conexión local). Como las credenciales
son válidas (las acabamos de introducir en la base de datos), el cliente debe
recibir un :kbd:`Access-Accept`.

Una alternativa es :command:`radclient`:

.. code-block:: console
   :emphasize-lines: 1,3

   $ echo "User-Name=cliente,User-Password=nolasabes" | radclient localhost auth testing123 
   Sent Access-Request Id 184 from 0.0.0.0:33957 to 127.0.0.1:1812 length 65
   Received Access-Accept Id 184 from 127.0.0.1:1812 to 127.0.0.1:33957 length 38


.. note:: Para depurar el funcionamiento, puede ejecutarse directamente el
   servicio con::

      # freeradius -X

.. caution:: Estas pruebas nos permiten comprobar que el servidor RADIUS
   funciona y nos autenticamos correctamente con los usuarios definidos, pero no
   son una prueba completa de que un punto de acceso configurado con seguridad
   |WPA|\ 2-Enterprise funcione. Esto es debido a que no implementan la
   autenticación |EAP|, sino otras más simples como |PAP| (la predeterminada) o
   |CHAP|. Véase :ref:`radius-auth`.

.. _radius-pa:

Autenticadores
==============
Para que el punto de acceso actúe como autenticador de nuestro servidores,
necesitamos configurar la seguridad de su red *wireless* del siguiente modo:

.. table:: Parámetros de configuración
   
   ================= ===================
    Modo             |WPA|\ 2-Enterprise
    Servidor radius  192.168.0.1
    Puerto           1812
    secreto          clavesecreta
   ================= ===================

donde hemos supuesto que nuestro servidor ocupa la |IP| *192.168.0.1*.

.. todo:: Añadir una captura de la pantalla de configuración de la seguridad de
   un punto de acceso.

Configuración adicional
=======================
Aparte de la configuración básica, pueden interesarnos otras funcionalidades.

.. _radius-auth:

Métodos de autenticación
------------------------
Los servidores |RADIUS| permiten distintos mecanismos de autenticación. Por eso,
al conectarmos usando |WPA|\ 2-Enterprise desde un cliente (un móvil, un
portátil) debemos eligir cómo se lleva a cabo el acceso:

.. image:: files/android-wifi-conf.png

Esta autenticación debe estar configurada en el servidor, ya que el punto de
acceso es un mero intermediario en la negociación. Sin embargo, en la
configuración expuesta hasta ahora no hemos hecho referencia a ello. Toca
hacerlo ahora.

.. rubric:: Un poco de teoría

Antes de meternos en harina es preciso entender cómo es la autenticación. La
autenticación en |WPA|\ 2-Enterprise es |EAP| y existen tres posibilidades:

.. _dragonfly:

a. Autenticación sin túnel |TLS| como es el caso de |EAP|\ -PWD, que
   logra la autenticación del cliente y la clave de sesión mediante el
   intercambio *Dragonfly*\ [#]_ . Otro caso es el de |EAP|\ - SIM en
   que servidor y cliente ya disponen de una clave simétrica predefinida en
   ambos extremos.

#. Autenticación con túnel |TLS| que usa certificados tanto en el servidor como
   en el cliente como es el caso de |EAP|\ -\ |TLS|. En este caso, no hay
   credenciales de cliente, ya que los clientes se autentican a través de
   certificados. Esto no quiere decir que no existan usuarios. Pueden existir,
   puesto que puede interesarnos definir políticas personales de acceso para
   cada uno de ellos, pero la autenticación es con el certificado del cliente y
   la identidad del propietario del certificado se lleva a cabo mediante algún
   campo de éste como el ``CN:``.

#. Autenticación con túnel |TLS|, pero sólo el servidor tiene certificado. El
   cliente sí tiene credenciales de acceso y esto exige, una vez que se ha
   establecido el túnel gracias al certificado del servidor, un método posterior
   (interior o de fase 2) que lleve a cabo la autenticación en sí. Por eso,
   cuando la autentición es de este tipo, se usan dos métodos:

   1. Método |EAP| *exterior*, que es el que posibilita el establecimiento del
      túnel. Es el caso de |EAP|\ -\ |PEAP| o |EAP|\ -\ |TTLS|.

   2. Método *interior*, que es el que posibilita la autenticación en sí con
      credenciales una vez que se estableció el tunel seguro. Si el exterior es
      |EAP|\ -\ |PEAP|, este método *interior* será |EAP| también forzosamente
      (como |EAP|\ - |GTC| o |EAP|\ - |MSCHAP|\ v2), pero si es |EAP|\ - |TTLS| no
      tiene por qué y soporta otros métodos como |PAP| o |CHAP|\ [#]_.

En consecuencia:

* Sólo en el caso (a) no tendremos que definir ningún certificado.
* Sólo en el caso (c) tendremos que definir dos métodos (y el cliente de la
  red wifi seleccionar los dos al establecer la conexión).
* Sólo en el caso (b), tendremos que definir, además del de servidor, un
  certificado de cliente que cumple la función de la credenciales.

Por último, es preciso afinar sobre :ref:`los certificados <cert-digital>`. Es
obvio que deben ser certificados confiables: los clientes deben confiar en que el
certificado del servidor no sea fraudulento, y el servidor debe confiar en los
certificados que identifican al cliente. Ello implica que deben estar firmados
por alguna |CA| raíz en la que confíen directamente o a través de una autoridad
intermedia\ [#]_, lo cual implica que el certificado de ésta deba estar
instalado en sus sistemas operativos.

La dificultad es que los certificados públicos de las |CA| reconocidas no se
suelen emitir para estas tareas de autenticación con |EAP|, por lo que se usa
como certificado raíz uno emitido por la propia organización. En el servidor
esto no es un problema, ya que es único y como administrador lo controlamos, por
lo que podremos instalar el certificado raíz que preparemos como cúspide de la
cadena de confianza tanto del propio certificado de servidor como de los
certificados de los clientes (en caso del método |EAP|\ -\ |TLS|), pero en los
clientes sí lo es, ya que son múltiples y en muchas ocasiones los proporciona el
propio usuario y no la organización. Nótese que al tener que confiar los
clientes en el certificado de servidor, aunque no haya certificados de clientes
(porque se use |EAP|\ -\ |PEAP|, por ejemplo), siempre es necesario actuar sobre
los dispositivos clientes para instalar en ellos el certificado de la |CA| raíz.
Lo habitual para solucionarlo es utilizar una herramienta de *gestión unificada
de puntos finales* (|UEM| por sus siglas en inglés).

.. rubric:: Configuración en Freeradius_

El meollo de gran parte de los expuesto está en el archivo
:file:`modules-available/eap` que debería estar habilitado por defecto. Es ahí
donde se declaran los métodos |EAP| que soporta nuestro servidor y qué
certificado de servidor se usa. Échemos un vistazo somero a su contenido para
entender qué métodos de autenticación se soportan y, por tanto, qué métodos
podrán elegir nuestros clientes.

El archivo, se compone de un bloque (``eap``) porque, precisamente, el archivo
define la configuración de este *framework* de autenticación. Dentro de él hay
una serie de subbloques (``peap``, ``gtc``, ``tls``, ``ttls``), etc. que definen
métodos |EAP| de autenticación (|EAP|\ -\ |PEAP|, |EAP|\ -\ |GTC|, etc.). La
única excepción es el bloque ``tls-config tls-common`` que no define un método
de autenticación, sino una configuración |TLS| llamada ``tls-common`` que usan
los métodos que basados en túneles |TLS|.

Observando ese archivo podemos ver qué métodos de autenticación |EAP|
soportamos. Por ejemplo, en el archivo no hay bloque ``pwd``, por tanto, no hay
soporte para |EAP|\ -PWD. Soportamos todos los definidos, aunque se puede
escoger uno predeterminado que se usará cuando el cliente no negocia cuál quiere
usar:

.. code-block:: none
   :emphasize-lines: 2

   eap {
      default_eap_type = md5  # Mejor peap o ttls
      # [...]
   }

.. todo:: Ver qué se puede hacer con el bloque pwd.

En el caso de nuestro servidor este método es |EAP|\ -\ MD5, que, por supuesto,
tiene su correspondiente bloque ``md5``. Este método, sin embargo, es
considerado obsoleto e inseguro y  se basa en que el servidor envía una
*salt* aleatorio al cliente y este para autenticarse calcula el *hash* de esa sal
y la contraseña de usuario, mientras que la identidad suele ir en claro. No es
nada recomendable, porque MD5 está roto y, además, un atacante malicioso puede
capturar la *salt*, el *hash* de respuesta e intentar hacer ataques de fuerza
bruta con diccionario para intentar obtener la contraseña. Sería más que
recomendable, pues:

- Cambiar esa línea para que el predeterminado sea otro.
- Eliminar el bloque de este método para evitar su soporte
- Comprobar si algún método externo basado en túnel |TLS| lo define como método
  interno predeterminado. Así, pues, deberíamos comprobar los bloques de |EAP|\
  -\ |PEAP| y |EAP|\ -\ |TTLS|. Si lo hacemos veremos, que el segundo de ellos
  lo define también, por lo que deberíamos cambiarlo a otro más seguro como
  ``mschapv2`` o ``gtc``:

  .. code-block:: none
     :emphasize-lines: 3

     ttls {
         tls = tls-common
         default_eap_type = md5  # Mejor gtc o mschapv2
         [...]
     }

.. todo:: Hablar de los certificados y inner-tunnel

.. _radius-eapol_test:

.. rubric:: Comprobación

Ya dejamos dicho que :ref:`radtest o radclient <radius-check>` no simulan por
completo un cliente |WPA|\ 2-Enterprise, por lo que usarlos no nos asegura que
la autenticación con un punto de acceso tenga éxito. Si queremos hacer una
simulación completa, debemos utilizar :command:`eapol_test` incluido en el
paquete :deb:`eapoltest`::

   # apt install eapoltest

A continuación toca crear un archivo (por ejemplo, :file:`/tmp/eapoltest.conf`)
con nuestra configuración de autenticación:

.. code-block:: ini

   # /tmp/eapoltest.conf
   network={
       key_mgmt=WPA-EAP
       eap=PEAP               # o TTLS
       identity="cliente"
       password="nolasabes"
       phase2="auth=MSCHAPV2" # o GTC (o PAP o CHAP, si usamos EAP-TTLS)
   }

Con este archivo podremos hacer una prueba completa:

.. code-block:: console
   :emphasize-lines: 1,3

   $ eapol_test -stesting123 -a127.0.0.1 -c /tmp/eapoltest.conf
   [...]
   SUCCESS

Conexiones simultáneas
----------------------

.. http://lists.freeradius.org/pipermail/freeradius-users/2016-April/083292.html
.. http://lists.freeradius.org/pipermail/freeradius-users/2017-January/086105.html
.. http://lists.freeradius.org/pipermail/freeradius-users/2016-March/thread.html#82510
.. https://wiki.freeradius.org/guide/faq#common-problems-and-their-solutions_simultaneous-use-doesn-t-work
.. https://fossies.org/linux/freeradius-server/doc/configuration/simultaneous_use


|LDAP|
------
.. todo:: Configurar |LDAP| como *backend* del servidor |RADIUS|.


|PAM|
-----
.. warning:: La configuración propuesta es incompatible con cualquier otro
   *backend* para almacenar usuarios, por lo que, si usamos esta autenticación,
   deberemos renunciar a cualquier otro *backend*.

La autenticación con |PAM|, que no está recomendada por los desarrolladores
exige:

#. Que el usuario *freeradius* pertenezca al grupo *shadow*, lo cual ya
   previene la instalación del paquete.

#. Que se incluya en :file:`users` la línea:

   .. code-block:: docker

      DEFAULT     Auth-Type=Pam

#. Que habilitemos el módulo de modo semejante a como hicimos con *sql*::

      # cd /etc/freeradius/3.0/mods-enabled
      # ln -s ../mods-available/pam

#. Que descomentemos en :file:`sites-enabled/default` y
   :file:`sites-enabled/inner-tunnel` la línea referente a |PAM|.

Para comprobar la autenticación :program:`freeradius` usa el servicio de |PAM|
*radiusd* que ya viene preparado en el paquete. Para cualquier modificación del
comportamiento predefinido, deberemos tener conocimientos de :ref:`cómo funciona
PAM <pam>`.

.. rubric:: Notas al pie

.. [#] El acrónimo coincide con el de *almacenamiento conectado a red*, con el
   que no debe confundirse y que se revisa dentro de las :ref:`arquitecturas de
   almacenamiento <arq-alm>`.

.. [#] Lo más que probable que varias aplicaciones del servidor usen bases de
   datos de este tipo y, por tanto, se tenga instalado el paquete
   :deb:`libsqlite3-0`. También es probable, no obstante, que no se tenga
   instalado el cliente :deb:`sqlite3`, pero es pequeño y solo se necesita para
   registrar los usuarios.

.. [#] Es una variante de un :ref:`intercambio Diffie-Hellman de clave elíptica
   efímero (ECDHE) <diffie-hellman>` en que el punto base de la curva no se
   comparte públicamente entre ambos extremos (como el resto de parámetros),
   sino que es generado de forma independiente en cada uno de ellos a partir de
   la contraseña de usuario y algunos otros datos. El nombre de usuario sí viaja
   en claro. Si el cliente no conoce la contraseña, entonce no podrá derivar
   correctamente el punto de la curva y el intercambio de clave Diffie-Hellmann
   no tendrá éxito.

.. [#] |PAP| y |CHAP| son métodos que se bastan por sí solos para la autenticación
   sin necesidad del túnel previo |TLS| (como podría serlo |EAP|\ -PWD. Pero
   son obsoletos, inseguros y, sobretodo, no son |EAP|, por lo que como métodos
   autosuficientes no pueden usarse en |WPA|\ 2-Enterprise.

.. [#] Para entender apropiadamente todo esto debería tener algunas nociones de
   Criptografía (revise el :ref:`apendice al respecto <crypto>`, si no es así).
   En particular, estamos refiriéndonos al concepto de :ref:`cadena de confianza
   <pki>`

.. |RADIUS| replace:: :abbr:`RADIUS (Remote Authentication Dial In User Service)`
.. |EAP| replace:: :abbr:`EAP (Extensible Authentication Protocol)`
.. |PEAP| replace:: :abbr:`PEAP (Protected Extensible Authentication Protocol)`
.. |NAS| replace:: :abbr:`NAS (Network Authentication Server)`
.. |TLS| replace:: :abbr:`TLS (Transport Layer Security)`
.. |UDP| replace:: :abbr:`UDP (User Datagram Protocol)`
.. |WPA| replace:: :abbr:`WPA (Wifi Protected Access)`
.. |TTLS| replace:: :abbr:`TTLS (Tunneled Transport Layer Security)`
.. |PAP| replace:: :abbr:`PAP (Password Authentication Protocol)`
.. |CHAP| replace:: :abbr:`CHAP (Challenge Hansshake Authentication Protocol)`
.. |MSCHAP| replace:: :abbr:`MSCHAP (MicroSoft CHAP)`
.. |GTC| replace:: :abbr:`GTC (Generic Token Card)`
.. |CA| replace:: :abbr:`CA (Certification Authority)`
.. |UEM| replace:: :abbr:`UEM (Unified Enpoins Management)`

.. _Freeradius: https://freeradius.org/
.. _SQLite: https://sqlite.org/
