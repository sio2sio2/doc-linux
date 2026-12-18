.. _radius:

Servidor |RADIUS|
*****************
|RADIUS| es un protocolo de autenticación y autorización para acceso a la red,
muy utilizado en redes *wifi*, que utiliza para el establecimiento de las
conexiones el puerto 1812/\ |UDP|. Permite que cada solicitante acceda a la red
utilizando una pareja de credenciales (usuario/contraseña) propias.

En el caso que queremos resolver, tenemos tres agentes:

#. Un servidor *Debian* que actúa como servidor |RADIUS|, cuya implementación
   más extendida de código abierto es Freeradius_. La instalación, como es
   habitual cuando existe paquete, es sumamente sencilla::

      # apt install freeradius

   En este servidor deberán almacenarse las credenciales de todos aquellos a los
   que se permite el acceso a la red.

#. El :dfn:`solicitante`, que es el dispositivo inalámbrico que pide acceso a
   la red. Deberá disponer de unas credenciales válidas para poder acceder.

#. Un *punto de acceso* que actúa como :dfn:`autenticador` o |NAS|\ [#]_
   (:dfn:`servidor de acceso a la red`) y que es el que permite acceder al
   *solicitante* consultando con el servidor |RADIUS| sus credenciales. Actúa,
   pues, como intermediario entre el *solicitante* y el servidor |RADIUS|.
   

.. image:: /guias/0226.seg/04.redes/files/radius.png

Para establecer un canal seguro de comunicación sobre el que discurra el
proceso de autenticación y autorización se utiliza |EAP|, que más que un
protocolo es un *framework* para crear protocolos concretos. Más adelante,
:ref:`profundizaremos en la autenticación <radius-auth>`.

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
      ipaddr = 192.168.1.1
      secret = clavesecreta
   }

También es posible indicar una red completa:

.. code-block:: docker

   client pas {
      ipaddr = 192.168.1.0/24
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
que nuestro servidor mínimo ya tenga soporte para ellas\ [#]_. Esta opción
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
reiniciemos. Además convendría comprobar que dentro del bloque ``authorize`` de los
archivos :file:`sites-available/default` y :file:`sites-available/inner-tunnel` se
encuentra el módulo listado:

.. code-block:: none
   :emphasize-lines: 3

   authorize {
      # [...]
      -sql
      # [...]
   }

El signo "-" significa que el módulo es opcional y el servidor tolerará que ese
módulo no esté habilitado. Por eso, el servicio funcionaba antes de que
hubiéramos habilitado ``sql``. 

.. note:: Estrictamente, |WPA|\ 2-Enterprise debe usar |EAP| para la autenticación
   y los métodos más habituales (|PEAP|, |TTLS|, PWD) buscan las fuentes
   de credenciales habilitadas en *inner-tunnel*, no en *default*. Sin embargo,
   cuando hacemos :ref:`comprobaciones de acceso con radtest <radius-check>`  no se
   usa |EAP|, sino mecanismos más simples como |PAP| o |CHAP|, de ahí que nos
   interese comprobar que la fuente de credenciales está también listada en
   *default*. Échele un vistazo a :ref:`radius-auth`.


Por último, reiniciamos::

   # invoke-rc.d freeradius restart

aunque, obviamente, no habrá credenciales almacenadas. Para ello debemos
insertar registros en la tabla *radcheck*. Por ejemplo, esto::

   # sqlite3 /var/cache/radius/users-sqlite.db <<EOF
   INSERT INTO radcheck
   VALUES (NULL, 'cliente', 'Cleartext-Password', ':=', 'nolasabes');
   EOF

crea unas credenciales *cliente/nolasabes*. Para comprobar que ha ido bien la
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

Para autenticar es más engorroso, pero tiene la ventaja de permitir el envío de
otro tipo de paquetes lo que nos permite depurar la configuración en otros casos
más complicados como se verá más adelante.

.. note:: Para depurar el funcionamiento, puede ejecutarse directamente el
   servicio con::

      # freeradius -X

.. caution:: Estas pruebas nos permiten comprobar que el servidor RADIUS
   funciona y nos autenticamos correctamente con los usuarios definidos, pero no
   son una prueba completa de que un punto de acceso configurado con seguridad
   |WPA|\ 2-Enterprise funcione porque:

   + Hemos hecho una prueba accediendo al servidor a través de la interfaz
     de *loopback*, pero el punto de acceso accederá a través de la interfaz
     real (lo cual habremos debido habilitar en :file:`clients.conf`).
   + La autenticación ha sido usando |PAP|, ya que :command:`radtest` es la
     que usa, y no con |EAP| que es lo que requiere |WPA|\ -Enterprise y esta
     orden no soporta.

.. _radius-pa:

Autenticadores
==============
Para que el punto de acceso actúe como autenticador de nuestros servidores,
necesitamos configurar la seguridad de su red *wireless* del siguiente modo:

.. table:: Parámetros de configuración
   
   ================= ===================
    Modo             |WPA|\ 2-Enterprise
    Servidor RADIUS  192.168.1.2
    Puerto           1812
    secreto          clavesecreta
   ================= ===================

donde hemos supuesto que nuestro servidor ocupa la |IP| *192.168.1.2*.

.. image:: files/router-wifi-seg.png

Configuración adicional
=======================
Aparte de la configuración básica, pueden interesarnos otras funcionalidades.

Otras fuentes de usuarios
-------------------------
Además del archivo :file:`users` y las bases de datos relacionales, podemos
definir otras fuentes para la obtención de usuarios y grupos:

|LDAP|
++++++
.. todo:: Configurar |LDAP| como *backend* del servidor |RADIUS|.


|PAM|
+++++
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

#. Que descomentemos en :file:`sites-available/default` y
   :file:`sites-available/inner-tunnel` la línea referente a |PAM|.

Para comprobar la autenticación :program:`freeradius` usa el servicio de |PAM|
*radiusd* que ya viene preparado en el paquete. Para cualquier modificación del
comportamiento predefinido, deberemos tener conocimientos de :ref:`cómo funciona
PAM <pam>`.

.. _radius-auth:

Métodos de autenticación
------------------------
Los servidores |RADIUS| permiten distintos mecanismos de autenticación. Por eso,
al conectarnos usando |WPA|\ 2-Enterprise desde un cliente (un móvil, un
portátil) debemos eligir cómo se lleva a cabo el acceso:

.. image:: files/android-wifi-conf.png
   :name: android-wifi-conf

Esta autenticación debe estar configurada en el servidor, ya que el punto de
acceso es un mero intermediario en la negociación. Sin embargo, en la
configuración expuesta hasta ahora no hemos hecho referencia a ello. Toca
hacerlo ahora.

.. rubric:: Un poco de teoría

Antes de meternos en harina es preciso entender cómo es la autenticación. RADIUS
permite distintos tipos de autenticación, pero, si nuestra intención es montarlo
para el acceso Wi-Fi, el estándar `IEEE 802.1X
<https://es.wikipedia.org/wiki/IEEE_802.1X>`_ obliga a que la autenticación sea
|EAP|, por lo que |WPA|\ 2-Enterprise exige un método de autenticación |EAP|.
Sin embargo, es útil darle soporte a los métodos no |EAP| en nuestro servidor
por dos razones:

+ Pueden encapsularse en la autenticación |EAP| como veremos más adelante.
+ Los :ref:`mecanismos de comprobación que hemos visto hasta ahora <radius-check>`
  los utilizan (:command:`radtest`, por ejemplo, soporta |PAP| y |CHAP|).

Dentro de estos métodos no |EAP| los más habituales son:

|PAP|
   Es un mecanismo muy simple de transporte de credenciales. El cliente envía
   sus credenciales al punto de acceso sin ninguna seguridad, por lo que
   alguien que escuche, podrá leerlas\ [#]_.

|CHAP|
   Es un mecanismo basado en un reto criptográfico, por lo que las credenciales
   no viajan en claro, pero aun así no es segura. Hay dos versiones: la clásica
   incluida en el :rfc:`1994` (que usa MD5 y obliga a guardar las contraseñas en
   texto plano) y |MSCHAP|, la versión de Microsoft desarrollada para los
   entornos *Windows* (cuya versión 2 cifra con |DES| y permite guardar
   contraseñas en formato MD4).

En lo referente a |EAP|, tenemos distintas posibilidades:

.. _dragonfly:

a. Autenticación sin túnel |TLS| como es el caso de |EAP|\ -PWD, que
   logra la autenticación del cliente y la clave de sesión mediante el
   intercambio *Dragonfly*\ [#]_ . Otro caso es el de |EAP|\ -SIM en
   que servidor y cliente ya disponen de una clave simétrica predefinida en
   ambos extremos.

#. Autenticación con túnel |TLS| que usa certificados tanto en el servidor como
   en el cliente como es el caso de |EAP|\ -\ |TLS|. En este caso, no hay
   credenciales de cliente, ya que los clientes se autentican a través de
   certificados. Esto no quiere decir que no existan usuarios. Existen, puesto
   que puede interesarnos definir políticas personales de acceso para cada uno
   de ellos, pero la autenticación es con el certificado del cliente y la
   identidad del propietario del certificado se lleva a cabo mediante algún
   campo de éste como el ``CN:``.

#. Autenticación con túnel |TLS|, pero sólo el servidor tiene certificado. El
   cliente sí tiene credenciales de acceso y esto exige, una vez que se ha
   establecido el túnel gracias al certificado del servidor, un método posterior
   (interior o de fase 2) que lleve a cabo la autenticación en sí. Por eso,
   cuando la autenticación es de este tipo, se usan dos métodos:

   1. Método |EAP| *exterior*, que es el que posibilita el establecimiento del
      túnel. Es el caso de |EAP|\ -\ |PEAP| o |EAP|\ -\ |TTLS|.

   2. Método *interior*, que es el que posibilita la autenticación en sí con
      credenciales una vez que se estableció el túnel seguro. Si el exterior es
      |EAP|\ -\ |PEAP|, este método *interior* será |EAP| también forzosamente
      (como |EAP|\ -\ |GTC| o |EAP|\ -\ |MSCHAP|\ v2), pero si es |EAP|\ -\ |TTLS| no
      tiene por qué y soporta otros métodos como |PAP| o |CHAP|\ [#]_.

   .. note:: La :ref:`captura que muestra la conexión con un sistema Android
      <android-wifi-conf>` muestra una conexión con este tipo de autenticación.
      En ella, la *identidad anónima* es el usuario que se usa para establecer
      el túnel |TLS|, y no el usuario de autenticación. Por lo general, no tiene
      importancia y vale con *anonymous*, aunque el servidor RADIUS puede
      establecer filtros o forzar a que tenga un valor determinado.

      En cuanto al certificado de la |CA| que nos sirve para validar el
      certificado, hemos indicado que no se valida, pero, si se hiciera,
      aparecería otro campo que pregunta sobre el dominio. Este dominio
      es el dominio para el que debe ser valido el certificado del servidor,
      como ocurre en los :ref:`certificados de servidor web <server-cert>`.

En consecuencia:

* Sólo en el caso (a) no tendremos que definir ningún certificado.
* Sólo en el caso (c) tendremos que definir un certificado y dos métodos (y el
  cliente de la red wifi seleccionar los dos al establecer la conexión).
* Sólo en el caso (b), tendremos que definir, además del de servidor, un
  certificado de cliente que cumple la función de las credenciales.

.. _radius-cert:

Por último, es preciso afinar sobre :ref:`los certificados <cert-digital>`. Es
obvio que deben ser certificados confiables: los clientes deben confiar en que el
certificado del servidor no sea fraudulento, y el servidor debe confiar en los
certificados que identifican al cliente. Ello implica que deben estar firmados
por alguna |CA| raíz en la que confíen directamente o a través de una autoridad
intermedia\ [#]_, lo cual implica que el certificado de ésta deba estar
instalado en sus sistemas operativos.

El inconveniente de los certificados públicos emitidos por |CA| reconocidas es doble:

+ No suelen incluir el |OID| que identifica al certificado como destinado a la
  autenticación (|EAP|) (:rfc:`4334`), aunque en los clientes se puede
  deshabilitar que se requiera (en Android y Linux es el comportamiento
  predeterminado y en *Windows* se puede ajustar).
+ Aunque el servicio RADIUS es interno para la organización, obtener el certificado
  puede requerir exponer el servidor a internet (o al menos transferirlo desde
  la máquina expuesta con la que se obtiene).

Por eso, aunque en teoría un certificado para servidor web puede servir para
establecer el túnel, es habitual que se use como certificado raíz uno emitido
por la propia organización. En el servidor esto no es un problema, ya que es
único y como administrador lo controlamos, por lo que podremos instalar el
certificado raíz que preparemos como cúspide de la cadena de confianza tanto del
propio certificado de servidor como de los certificados de los clientes (en caso
del método |EAP|\ -\ |TLS|), pero en los clientes sí lo es, ya que son múltiples
y en muchas ocasiones los proporciona el propio usuario y no la organización.
Nótese que al tener que confiar los clientes en el certificado de servidor,
aunque no haya certificados de clientes (porque se use |EAP|\ -\ |PEAP|, por
ejemplo), siempre es necesario actuar sobre los dispositivos clientes para
instalar en ellos el certificado de la |CA| raíz.  Lo habitual para solucionarlo
es utilizar una herramienta de *gestión unificada de puntos finales* (|UEM| por
sus siglas en inglés).

.. rubric:: Configuración en Freeradius_

El meollo de gran parte de lo expuesto está en el archivo
:file:`mods-available/eap` que debería estar habilitado por defecto. Es ahí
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
los métodos basados en túneles |TLS|.

Observando ese archivo podemos ver qué métodos de autenticación |EAP|
soportamos:

|EAP|\ -MD5
   Es un mecanismo **obsoleto e inseguro**, que se basa en que el servidor envía
   una *salt* aleatorio al cliente y éste para autenticarse calcula el *hash* de
   esa sal y la contraseña de usuario, mientras que la identidad suele ir en
   claro.  No es nada recomendable, porque MD5 está roto y, además, un atacante
   malicioso puede capturar la *salt*, el *hash* de respuesta e intentar hacer
   ataques de fuerza bruta con diccionario para intentar obtener la contraseña.
   Por eso convendría desterrarlo de nuestra configuración. Para empezar es el
   predeterminado que se usará cuando el cliente no negocia cuál quiere usar:

   .. code-block:: none
      :emphasize-lines: 2

      eap {
         default_eap_type = md5  # Mejor peap o ttls
         # [...]
      }

   Así que mejor lo sustituimos por otro. Además, si buscamos encontraremos un
   bloque ``md5`` que sería mejor eliminar o comentar por completo.
  
   Por último, deberíamos comprobar que ninguno de los bloques de métodos que
   crean un túnel |TLS| (|EAP|\ -\ |PEAP| y |EAP|\ -\ |TTLS|) cita |EAP|\ -MD5
   como su mecanismo interior predeterminado de autenticación.

|EAP|\ -\ |PEAP|
   Es un protocolo que establece un túnel |TLS| para realizar dentro de él la
   autenticación. Su configuración básica es:

   .. code-block:: none

      peap {
              tls = tls-common
              default_eap_type = mschapv2
              # [...]
              virtual_server = "inner-tunnel"
      }

   que indica que:

   - El bloque ``tls-common`` contiene la configuración para crear el túnel |TLS|.
   - El método interior de autenticación por defecto es |MSCHAP|\ v2, pero el
     cliente podrá escoger cualquiera dentro de los que el servidor permite que
     precisamente están recogidos en el propio archivo que estamos consultando
     (|MSCHAP|\ v2 y |GTC|).
   - Qué ocurre dentro del túnel (básicamente lo que diga el archivo
     :file:`sites-available/inner-tunnel` que es el que tiene un bloque con el
     nombre homónimo).
   
   En principio, nos basta así.

|EAP|\ -\ |TTLS|
   La configuración básica es la misma que para |EAP|\ -\ |PEAP| con una
   salvedad que es importante:

   .. code-block:: none
      :emphasize-lines: 3

      ttls {
              tls = tls-common
              default_eap_type = md5  # Cambiar a mschapv2 o pap
              # [...]
              virtual_server = "inner-tunnel"
      }

   El método interior |EAP| predeterminado es ``md5``, pero nos lo hemos
   cargado, así que debemos cambiarlo a otro como ``mschapv2``. En cualquier
   caso, la gran diferencia respecto a |PEAP| es que |TTLS| permite dentro del
   túnel métodos que no sean |EAP|, por lo que el cliente podrá elegir entre
   todos los métodos que se desglosan en los bloques ``authorize`` y
   ``authenticate`` de :file:`sites-available/inner-tunnel` entre los que
   forzosamente estará |EAP| (para que la configuración sirva para |PEAP| que
   está obligado a usarlo), pero también |PAP| o |CHAP|, entre otros.

|EAP|\ -PWD
   No hay soporte para él, porque el bloque ``pwd`` está comentado. Es un método
   fiable, así que podríamos darle soporte descomentando al menos las siguientes
   líneas:

   .. code-block:: none

      pwd {
         group = 19
         server_id = dptoinfo@iescdl.es
         [...]
         virtual_server = "inner-tunnel"
      }

   Nótese que hay una referencia (confusa) a *inner-tunnel* a pesar de que este
   método no crea un túnel y, por tanto, no hay nada que definir dentro del
   túnel. La causa está en que el servidor debe saber dónde consultar las
   contraseñas (si en :file:`users`, en |SQL|, en |LDAP|, etc.) y esta información
   está en el bloque ``authorize`` de *inner-tunnel*.

   .. note:: Este método es menos usado que |PEAP| o |TTLS| por tres razones
      fundamentalmente:

      + La identidad del cliente (nombre de usuario) viaja en claro, por lo
        que puede ser interceptada, cosa que no ocurre en los métodos basados
        en túnel |TLS| en que las credenciales reales viajan cifradas en el
        túnel y se usa un nombre de usuario distinto (habitualmente *anonymous*)
        para el establecimiento del túnel.
      + Tiene un pobre soporte en *Windows* y *Mac*.
      + Obliga a guardar las contraseñas en claro (véase :ref:`contraseñas
        ofuscadas <radius-crypt-passwd>`).

      Sin embargo, es seguro ya que al basarse en un acuerdo de clave
      *Dragonfly* y no en su transporte (véase :ref:`hibrido`), el cliente
      nunca envía la contraseña al servidor, por lo que ni puede ser
      interceptada por un tercero ni obtenida por un punto de acceso
      fraudulento.

|EAP|\ -\ |TLS|
   En este la configuración básica es:

   .. code-block:: none

      tls {
              tls = tls-common
      }

   y no requiere más.

|EAP|\ -\ |GTC|
   Viene con esta configuración:

   .. code-block:: none

      gtc {
              auth-type = PAP
      }

   Este protocolo es básicamente un envoltorio |EAP| para el transporte de
   credenciales (como es el caso de |PAP| o credenciales |LDAP|, por ejemplo),
   por lo que su configuración consiste en indicar cuál es el protocolo
   encapsulado. Su mayor inconveniente es que no tiene soporte nativo en
   sistemas *Windows*.

   .. note:: Nótese que |CHAP| no es posible, porque es un reto criptográfico,
      no un transporte de credenciales.

|EAP|\ -\ |MSCHAP|\ v2
   También está incluido en el archivo y su configuración básica no necesita
   nada en particular.
   
Además de desglosarse los métodos |EAP| aceptados, el archivo incluye un bloque
``tls-config`` con nombre ``tls-common`` para definir cómo se construye: qué
certificado y clave privada se usa, qué servicio |OCSP| puede usar el cliente
para comprobar certificados, etc. En el archivo que viene con el certificado es
autofirmado (*snakeoil* en *Debian*). Véase más adelante :ref:`sobre
certificados <radius-cert>`.

.. seealso:: Para consultar los principales protocolos creados con |EAP| puede
   consultar `este artículo de Intel
   <https://www.intel.es/content/www/es/es/support/articles/000006999/wireless/legacy-intel-wireless-products.html>`_.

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
       eap=PEAP               # o TTLS o PWD.
       identity="cliente"
       password="nolasabes"
       phase2="auth=MSCHAPV2" # o GTC (o PAP o CHAP, si usamos EAP-TTLS)
   }

.. note:: En caso de escoger |EAP|\ -PWD, no existe método interior, así que
   :code:`phase2` es una línea que sobra.

Con este archivo podremos hacer una prueba completa:

.. code-block:: console
   :emphasize-lines: 1,3

   $ eapol_test -stesting123 -a127.0.0.1 -c /tmp/eapoltest.conf
   [...]
   SUCCESS

.. _radius-crypt-passwd:

Contraseñas ofuscadas
---------------------
En la configuración vista hasta ahora, hemos almacenado las contraseñas en claro
(``Cleartext-Password``) y eso es un enorme problema de seguridad si se
compromete el servidor. Por eso, RADIUS permite almacenar las contraseñas
ofuscadas con una función de *hash* usando |MCF| (véase las :ref:`explicaciones
sobre /etc/shadow <etc_shadow>`, que también usa esa convención).

Optar por ofuscar las contraseñas, sin embargo, nos limita los métodos de
autenticación que podremos soportar a:

+ |PAP|.
+ |EAP|\ -\ |TTLS| + |PAP|.
+ |EAP|\ -\ |PEAP| + |GTC|, el cual a su vez deberá encapsular |PAP|.

Por tanto, debemos revisar los archivos citados bajo el :ref:`epígrafe anterior
<radius-auth>` (:file:`sites-available/default`,
:file:`sites-available/inner-tunnel`, :file:`mods-available/eap`) para
asegurarnos de que sólo esos tres métodos son los aceptados\ [#]_.

Hecho lo anterior, almacenar ofuscadas las contraseñas es muy sencillo: en vez
de usar en los registros ``Cleartext-Password`` debemos usar ``Crypt-Password``
y generar la cadena ofuscada con :ref:`mkpasswd <mkpasswd>` del paquete
:deb:`whois`:

.. code-block:: console
   :emphasize-lines: 3

   # sqlite3 /var/cache/radius/users-sqlite.db <<EOF
   INSERT INTO radcheck
   VALUES (NULL, 'cliente', 'Crypt-Password', ':=', '$(mkpasswd -s)');
   EOF

La orden nos pedirá la contraseña de forma interactiva. Si quisiéramos indicarla
dentro de la orden:

.. code-block:: console
   :emphasize-lines: 3

   # sqlite3 /var/cache/radius/users-sqlite.db <<EOF
   INSERT INTO radcheck
   VALUES (NULL, 'cliente', 'Crypt-Password', ':=', '$(mkpasswd nolasabes)');
   EOF

Grupos
------
Los usuarios de RADIUS pueden pertenecer a grupos lo que permite establecer
políticas sin tener que asignarlas individualmente a cada usuario.  Por ejemplo,
podríamos distinguir entre el grupo *pringaos* y el grupo *privilegiaos*. Todos
los usuarios que pertenecen al primero puede tener una limitación horaria de 8:00
a 12:00 sólo en días laborables y todos los del segundo una limitación de
8:00-20:00 todos los días.

Con :file:`users` no podemos definir grupos, pero sí si utilizamos como fuente
de datos |SQL|:

.. code-block:: sql

   INSERT INTO radusergroup
   VALUES (NULL, 'cliente', 'pringaos', 1);

En este caso, hemos añadido (en la tabla ``radusergroup`` que es la apropiada)
el usuario *cliente* al grupo *pringaos* con un orden de procesamiento de **1**.
El grupo no se ha creado antes, porque no hay tabla dedicada a tal cosa. Por
otro lado es importante entender qué es el orden de procesamiento, aunque el
campo se llame prioridad.

Cuando RADIUS evalúa un atributo, revisa primero si se asignó particularmente
para el usuario y luego si se asignó para los grupos a los que pertenece en el
orden de procesamiento que se definió al agregarlo al grupo\ [#]_. Además, al
darle valor a atributo se pueden usar dos operadores:

+ El operador ``:=`` sobrescribe cualquier valor anterior definido.
+ El operador ``=`` respeta cualquier valor anterior definido.

.. warning:: Sin embargo, para cualquier atributo que se incluya en la tabla
   ``radcheck``, si la intención es asignar, asegúrese de usar siempre ``:=``.

Volveremos a esto con ejemplos, cuando sepamos cómo definir algunas
limitaciones.

.. note:: Téngase en cuenta que si para un grupo se ha definido una restricción
   con ``:=`` y un usuario pertenece a ese grupo, ya no se podrá definir para él
   una restricción particular sobre lo mismo, puesto el grupo se evalúa después.

Limitaciones
------------
Nos hemos circunscrito a definir usuarios válidos, pero un servidor RADIUS permite
establecer distintas políticas que limiten el acceso como:

- Máximo número de conexiones simultáneas
- Máximo tiempo de uso diario o mensual.
- Máximo volumen de tráfico diario o mensual.
- Horario de acceso.
- Duración máxima de sesión.

Obsérvese que podemos distinguir en estas limitaciones:

a. Accesos que, por haberse superado ya el límite, se sabe que se tienen
   que rechazar como lo son el horario de acceso, si accedemos fuera de él, o el
   número máximo de conexiones simultáneas, si ya las hemos alcanzado. Estas
   limitaciones las informa RADIUS enviando un paquete ``Access-Reject``
   en vez de un paquete ``Access-Accept``.

#. Accesos que aún no han alcanzado el límite, pero que lo alcanzarán en el
   futuro, como lo son el horario de acceso, si accedemos dentro de él, la
   duración máxima de sesión, o el tiempo máximo de uso, si aún no lo hemos
   alcanzado. Estas limitaciones las informa RADIUS enviando un campo
   ``Session-Timeout`` en el paquete ``Access-Accept``, es decir, el servidor
   RADIUS informa al punto de acceso que debe aceptarse la conexión, pero le
   informa cuándo debe desconectar al cliente.

#. Accesos, que aún no han alcanzado el límite, y que no puede estimarse cuándo
   se alcanzarán como el máximo volumen de tráfico. En estos casos, el servidor
   RADIUS informa al punto de acceso en el momento de sobrepasar el límite con
   un paquete ``Disconnect-Request`` (o ``CoA-Request`` si alcanzar el límite
   supone una modificación de las condiciones de conexion como disminuir la
   velocidad y no una desconexión).

Además, según la información que necesite el servidor RADIUS podemos
distinguir:

a. Limitaciones que pueden calcularse con el propio acceso, como el horario de
   acceso o la duración máxima de sesión.

#. Limitaciones que exigen que el servidor RADIUS sea periódicamente informado
   por el punto de acceso como el número de conexiones simultáneas que exigen
   que el servidor sea informado de cuándo empieza o acaban las conexiones, o
   el volumen máximo de tráfico que requiere que se le informe del consumo. En
   estos casos, el servidor recibe esta información por un puerto distinto al
   que recibe las consultas sobre autenticación, el puerto de *accounting* que
   habitualmente es el **1813**.

Todas estas disquisiciones son importantes porque dependiendo del *software* de
que disponga el punto de acceso, se podrán implementar o no, ya que el hecho de
que uno permita la autenticación con |WPA|\ 2-Enterprise, no supone que luego
tenga en cuenta ``Session-Timeout`` o que tenga implementado el servicio que
informa periódicamente al servidor a través del puerto de *accounting*. De
hecho, si el punto de acceso, no nos da la posibilidad de definir este puerto,
es casi seguro que no lo implementará.

Dicho esto, comencemos con algunas configuraciones:

.. rubric:: Horario de acceso

La limitación por horario se basa en el atributo ``Login-Time`` y el módulo::

   $ readlink mods-enabled/logintime 
   ../mods-available/logintime

que en principio debería estar ya habilitado. Si echamos un vistazo a ese
archivo veremos que se ha establecido 1 minuto (60 segundos) como el tiempo
mínimo que debe quedar a la franja horaria para que se acepte la conexión:

.. code-block:: console
   :emphasize-lines: 4

   $ cat mods-enabled/logintime
   logintime {
      # [...]
      minimum_timeout = 60
   }

Además, debemos asegurarnos de que en el bloque ``authorize`` del archivo
:file:`sites-available/default` se encuentra incluido el módulo:

.. code-block:: none
   :emphasize-lines: 5

   authorize {
      # [...]
      -sql
      # [...]
      logintime
      # [...]
   }

Como se ve, el módulo debe estar listado después de ``sql``. Hasta aquí nos
hemos limitado a comprobar que nuestro servidor está preparado para atender las
limitaciones de horario que definamos. Además, tenemos que tener presente que
estas limitaciones están referidas a la hora local del servidor RADIUS por lo
que conviene que esta hora coincida con la del punto de acceso y los clientes
que se conectan.

Nos queda por último saber cómo definir los horarios válidos de acceso. Las
reglas son sencillas:

* Para los días se puede usar *Mo*, *Tu*, *We*, *Th*, *Fr*, *Sa*, *Su*, *Wk*
  (días laborables de lunes a viernes) y *Any* o *Al* (cualquier día).
* Junto al día se añade el horario en la forma hhmm-hhmm. Por ejemplo, ``0800-1450``.
  Es válido que el primer momento sea mayor que el segundo (p. ej.
  ``1450-0800``) lo cual significa desde el comienzo del día al segundo momento
  y desde el primer momento al final del día (o sea, ``0000-0800`` y
  ``1450-2359``), o si se prefiere entender de otro modo, cualquier horario
  excepto el expresado (es decir, en todo momento excepto de ``0801-1449``).
  Además, un día sin horario significa todo el día.
* Se pueden indicar varios horarios separando por comas.

Ejemplos:

``Login-Time = Wk0815-1445``
   Cualquier día laborable entre las ocho y cuarto y las tres menos cuarto.

``Login-Time = Wk1445-0815,Sa,Su0800-1400``
   Cualquier día laborable en cualquier horario excepto las mañanas entre las
   ocho y dieciséis y las tres menos dieciséis minutos, todo el día del sábado y
   las mañanas de los domingos de ocho a dos.

¿Cómo establecemos estas restricciones? Para un usuario hay que escribir en la
tabla *radcheck*:

.. code-block:: sql

   INSERT INTO radcheck
   VALUES (NULL, 'cliente', 'Login-Time', ':=', 'Wk1445-0815,Sa,Su0800-1400');

Y para un grupo en la tabla *radgroupcheck*:

.. code-block:: sql

   INSERT INTO radgroupcheck (groupname, attribute, op, value)
   VALUES ('pringaos', 'Login-Time', '=', 'Wk0815-1445');

.. note:: Obsérvese que si *cliente* pertenece al grupo *pringaos*, prevalece su
   horario de acceso particular, cosa que no habría ocurrido si hubiéramos usado
   ``:=`` para definir la limitación del grupo.

.. note:: Esta restricción también puede definirse exclusivamente para usuarios
   de modo muy sencillo en :file:`users` en la línea en la que se define el
   usuario:

   .. code-block:: none

      usuario1     Cleartext-Password := "contraseña1", Login-Time := 'Wk1445-0815,Sa,Su0800-1400'

Ahora hagamos :ref:`comprobaciones con radtest <radius-check>`. Dentro del
horario válido debemos obtener:

.. code-block:: console
   :emphasize-lines: 2, 9, 11

   $ radtest cliente nolasabes localhost 10 testing123
   Sent Access-Request Id 147 from 0.0.0.0:51351 to 127.0.0.1:1812 length 77
        User-Name = "cliente"
        User-Password = "nolasabes"
        NAS-IP-Address = 127.0.1.1
        NAS-Port = 10
        Message-Authenticator = 0x00
        Cleartext-Password = "nolasabes"
   Received Access-Accept Id 147 from 127.0.0.1:1812 to 127.0.0.1:51351 length 44
        Message-Authenticator = 0xf0828a8760d25700db35a6d60ddffbcc
        Session-Timeout = 15720

Fuera del horario, en cambio obtendremos un ``Access-Reject``.

.. tip:: Para hacer pruebas en distinto horario. Podemos instalar :deb:`faketime` y
   arrancar manualmente :command:`freeradius` haciéndole creer que trabaja a
   distintas horas y días::

      # faketime '15:00' freeradius -X
      # faketime 'next Sunday 14:45' freeradius -X

.. caution:: Si realiza las pruebas con un punto de acceso y un dispositivo
   móvil, tenga presente que en el estándar 802.11i se considera el cacheo de la
   |PMK| (una clave maestra de sesión) para acelerar la autenticación. Por ese
   motivo, si prueba a conectar y tiene éxito, y luego introduce una limitación
   para que falle el acceso y vuelve a probar, seguirá conectado, aunque ya no
   debiera hacerlo. Para eliminar este cacheo, puede simplemente olvidar la
   conexión en su dispositivo móvil y volver a configurarla. 

.. rubric:: Duración máxima de sesión

Esta limitación es muy sencilla, ya que no necesita más que definir directamente
el atributo ``Session-Timeout``. Por tanto, podemos hacer lo siguiente:

.. code-block:: sql

   -- Limitación para usuario: 2 minutos
   INSERT INTO radreply
   VALUES (NULL, 'cliente', 'Session-Timeout', '=', '120');

   -- Limitación para grupo: 2 minutos
   INSERT INTO radgroupreply
   VALUES (NULL, 'pringaos', 'Session-Timeout', '=', '120');

La limitación es ridícula, pero nos puede servir para comprobar rápidamente si
nuestro punto de acceso atiende a este atributo. Para comprobar la configuración
podemos recurrir a :command:`radtest` y ver si el atributo se incluye en la
respuesta ``Access-Accept``:


.. code-block:: console
   :emphasize-lines: 2, 9, 11

   $ radtest cliente nolasabes localhost 10 testing123
   Sent Access-Request Id 254 from 0.0.0.0:50218 to 127.0.0.1:1812 length 77
           User-Name = "cliente"
           User-Password = "nolasabes"
           NAS-IP-Address = 127.0.1.1
           NAS-Port = 10
           Message-Authenticator = 0x00
           Cleartext-Password = "nolasabes"
   Received Access-Accept Id 254 from 127.0.0.1:1812 to 127.0.0.1:50218 length 44
           Message-Authenticator = 0xb5ebeb615f98a5665dcfc948ab5633d9
           Session-Timeout = 120

Como se ve el tiempo de conexión restante se envía. Si al probar con un
dispositivo móvil, el punto de acceso no lo expulsa pasado el tiempo, entonces
es defecto del punto de acceso, que no atiende a este atributo.

.. rubric:: Conexiones simultáneas

Esta limitación (``Simultaneous-Use``) exige habilitar la contabilidad, esto es,
que el servidor atienda a la información que recibe del punto de acceso y la
apunte en la base de datos. Sin embargo, a diferencia de otras basadas en
límites de tiempo o de tráfico acomulados, no requiere ``sqlcounter`` y le basta
con ``sql``.

Los prerrequisitos para que podamos establecer limitaciones en las conexiones
simultáneas son:

* Que en :file:`mods-config/sql/main/sqlite/queries.conf`:

  + Esté descomentada la variable *simul_count_query*.
  + Esté descomentada la variable *simul_verify_query* y, además, corregido
    un *bug* en la definición de la variable: ``${group_attribute}`` debe
    ser ``SQL-User-Name`` como en el caso de la variable anterior.

* Que en :file:`sites-available/default` los bloques ``session`` y
  ``accounting`` tenga descomentado el módulo ``sql``:

  .. code-block:: none

     session {
         # [...]
         sql
         # [...]
     }

   Esto dará soporte a protocolos que no establecen un túnel |TLS| como |EAP|\
   -PWD.

* Que en :file:`sites-available/inner-tunnel`:

  + El bloque ``session`` tenga descomentado el módulo ``sql``
  + El bloque ``post-auth`` tenga descomentado el bloque:

    .. code-block:: none

       update outer.session-state {
            User-Name := &User-Name
       }

    para que el atributo ``User-Name`` no sea el cliente del método exterior
    (habitualmente el genérico *anonymous*), sino el real con que se autentica
    en el método interior.

  Esto dará soporte a protocolos que establecen túnel |TLS| como |EAP|\ -\ |PEAP|
  o |EAP|\ -\ |TTLS|.

Una vez hecho esto ya podemos definir límites para usuarios o grupos:

.. code-block:: sql

   -- El usuario cliente sólo puede estar conectado desde dos dispositivos
   INSERT INTO radcheck
   VALUES (NULL, 'cliente', 'Simultaneous-Use', ':=', '2');

   -- Los pringaos sólo pueden conectarse desde un dispositivo a la vez.
   INSERT INTO radgroupcheck
   VALUES (NULL, 'pringaos', 'Simultaneous-Use', '=', '1');

Y listo: tenemos el servidor montado con una limitación de conexiones
simultáneas. Ahora simulemos conexiones::

   $ radtest cliente nolasabes localhost 10 testing123
   $ echo 'User-Name = "cliente", Acct-Status-Type = Start, Acct-Session-Id = "sesion-001", NAS-IP-Address = 127.0.0.1' \
      | radclient -x 127.0.0.1:1813 acct testing123

Esta es una conexión y debería haber tenido reflejo en la base de datos:

.. code-block:: sql

   SELECT count(*) FROM radacct WHERE username = 'cliente' AND acctstoptime IS NULL;
   1

Las sesiones abiertas del usuario cliente son **1**. Probemos a abrir otra::

   $ radtest cliente nolasabes localhost 10 testing123
   $ echo 'User-Name = "cliente", Acct-Status-Type = Start, Acct-Session-Id = "sesion-002", NAS-IP-Address = 127.0.0.1' \
      | radclient -x 127.0.0.1:1813 acct testing123

Y ahora, la cuenta en la base de datos nos debería dar **2**. Si probamos a
intentar conectarnos por tercera vez, deberíamos recibir un ``Access-Reject``::

   $ radtest cliente nolasabes localhost 10 testing123

Así que vamos a cerrar una de las conexiones de *cliente*::

   $ echo 'User-Name = "cliente", Acct-Status-Type = Stop, Acct-Session-Id = "sesion-001", Acct-Session-Time = 1200' \
      | radclient -x 127.0.0.1:1813 acct testing123

Ahora la conexión se ha cerrado, por lo que vuelve a existir la posibilidad de
que el cliente se conecte.

.. rubric:: Notas al pie

.. [#] El acrónimo coincide con el de *almacenamiento conectado a red*, con el
   que no debe confundirse y que se revisa dentro de las :ref:`arquitecturas de
   almacenamiento <arq-alm>`.

.. [#] Lo más que probable que varias aplicaciones del servidor usen bases de
   datos de este tipo y, por tanto, se tenga instalado el paquete
   :deb:`libsqlite3-0`. También es probable, no obstante, que no se tenga
   instalado el cliente :deb:`sqlite3`, pero es pequeño y solo se necesita para
   registrar los usuarios.

.. [#] Entre el punto de acceso y el servidor RADIUS la contraseña sí se ofusca,
   ya que se aplica una operación XOR entre la contraseña y el secreto
   compartido junto al identificador de la petición (*Request Authenticator*),
   aprovechando que XOR es una operación reversible:

   .. math::

      A \oplus B &= C \\
      C \oplus B &= A

   El punto de acceso hace la operación entre **A** (la contraseña en claro) y
   **B** (el secreto compartido y *Request Authenticator*) y transmite **C**;
   el servidor RADIUS, la operación entre **C** y **B** y recupera **A**.

.. [#] Es una variante de un :ref:`intercambio Diffie-Hellman de clave elíptica
   efímero (ECDHE) <diffie-hellman>` en que el punto base de la curva no se
   comparte públicamente entre ambos extremos (como el resto de parámetros),
   sino que es generado de forma independiente en cada uno de ellos a partir de
   la contraseña de usuario y algunos otros datos. El nombre de usuario sí viaja
   en claro. Si el cliente no conoce la contraseña, entonces no podrá derivar
   correctamente el punto de la curva y el intercambio de clave Diffie-Hellman
   no tendrá éxito.

.. [#] |PAP| y |CHAP| son métodos que se bastan por sí solos para la autenticación
   sin necesidad del túnel previo |TLS| (como podría serlo |EAP|\ -PWD). Pero
   son obsoletos, inseguros y, sobre todo, no son |EAP|, por lo que como métodos
   autosuficientes no pueden usarse en |WPA|\ 2-Enterprise.

.. [#] Para entender apropiadamente todo esto debería tener algunas nociones de
   Criptografía (revise el :ref:`apéndice al respecto <crypto>`, si no es así).
   En particular, estamos refiriéndonos al concepto de :ref:`cadena de confianza
   <pki>`

.. [#] Teóricamente, también podemos deshabilitar el soporte para |CHAP| y
   |MSCHAP|, eliminando de :file:`mods-enabled/` los archivos :file:`chap` y
   :file:`mschap`, pero hay otros archivos que hacen referencia a ellos, así que
   es más fácil, mantenerlo.

.. [#] Si se agregó el usuario a dos grupos con el mismo orden de procesamiento,
   el comportamiento no está definido y es imprevisible.

.. |RADIUS| replace:: :abbr:`RADIUS (Remote Authentication Dial In User Service)`
.. |EAP| replace:: :abbr:`EAP (Extensible Authentication Protocol)`
.. |PEAP| replace:: :abbr:`PEAP (Protected Extensible Authentication Protocol)`
.. |NAS| replace:: :abbr:`NAS (Network Access Server)`
.. |TLS| replace:: :abbr:`TLS (Transport Layer Security)`
.. |UDP| replace:: :abbr:`UDP (User Datagram Protocol)`
.. |WPA| replace:: :abbr:`WPA (Wifi Protected Access)`
.. |TTLS| replace:: :abbr:`TTLS (Tunneled Transport Layer Security)`
.. |PAP| replace:: :abbr:`PAP (Password Authentication Protocol)`
.. |CHAP| replace:: :abbr:`CHAP (Challenge Handshake Authentication Protocol)`
.. |MSCHAP| replace:: :abbr:`MSCHAP (MicroSoft CHAP)`
.. |GTC| replace:: :abbr:`GTC (Generic Token Card)`
.. |CA| replace:: :abbr:`CA (Certification Authority)`
.. |UEM| replace:: :abbr:`UEM (Unified Enpoint Management)`
.. |SQL| replace:: :abbr:`SQL (Structured Query Language)`
.. |PMK| replace:: :abbr:`PMK (Pairwise Master Key)`
.. |OID| replace:: :abbr:`OID (Object IDentifier)`
.. |OCSP| replace:: :abbr:`OCSP (Online Certificate Status Protocol)`
.. |MCF| replace:: :abbr:`MCF (Modular Crypt Format)`
.. |DES| replace:: :abbr:`DES (Data Encryption Standard)`

.. _Freeradius: https://freeradius.org/
.. _SQLite: https://sqlite.org/
