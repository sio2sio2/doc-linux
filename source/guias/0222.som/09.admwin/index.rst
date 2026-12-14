.. _som-admwin:

Administración básica de *Windows* 10
*************************************

.. warning:: Los contenidos son absolutamente precarios y sólo ofrecen unas
   pinceladas, salvo en el caso de los permisos en que se ofrece una descripción
   algo pormenorizada del sistema de permisos. 

.. _usu-windows:

Gestión de usuarios
===================
.. note:: Nos centramos en usuarios y grupos locales.

* Hay varios modos de gestionarlos, pero el modo más compacto y completo de
  hacerlo es a través de la sección correspondiente de la
  :program:`Administración de equipos` (o ejecutando directamente :program:`netplwiz`).

* A grandes rasgos hay tres **usuarios** locales definidos:

  - El *Administrador*, desactivado (por eso no aparece en el acceso).
  - El *Invitado*, desactivado también y que se caracteriza por tener acceso
    limitado a las aplicaciones.
  - El usuario definido durante la instalación, que es un usuario administrador
    con capacidad para acceder a la configuración del sistema. Lo más juicioso
    es **no usarlo habitualmente, sino crear otro sin permisos de
    administración**.

* Hay varios grupos predefinidos, aunque podemos centrarnos en:

  - *Administradores*, que son aquellos con control total sobre el equipo. El
    usuario definido durante la instalación pertenece a este grupo.

  - *Usuarios*, a los que se les permite llevar a cabo las tareas más
    habituales como ejecutar aplicaciones o imprimir.

  - *Invitados*, son usuarios con acceso limitado a los que, además, se les crea
    un perfil temporal que se crea al abrir una sesión y se borra al cerrarla.
    El usuario *Invitado* pertenece a este grupo.

  .. seealso:: En `este enlace de forsenergy.com
     <https://forsenergy.com/es-es/lug/html/8b53e8eb-37e8-4728-9e24-768348b8b32f.htm>`_
     se explican todos los usuarios predefinidos.

* Los usuarios tienen su perfil personal en la ruta
  :file:`C:\\Users\\nombre_usuario`, de manera que:

  - Cada vez que se crea ese directorio personal se copia el contenido de
    :file:`C:\\Users\\Default` (oculto), exactamente del mismo modo que en *Linux*
    se hace con :file:`/etc/skel`.

  - Se hace accesible todo el contenido que se encuentra dentro de
    :file:`C:\\Users\\Public`. Por ejemplo, si en :file:`C:\\Users\\Public\\Desktop`
    se añade un archivo, ese archivo lo verán todos los usuarios en su
    escritorio.

  - :file:`C:\\Users\\nombre_usuario\\NTUSER.DAT` almacena la configuración
    personal del usuario, de suerte que cada vez que éste inicia sesión, se
    carga el contenido de este archivo en el registro y se aplica la
    configuración (p.e. cuál es la imagen de fondo de escritorio).

Seguridad
=========
.. _dac-windows:

*Windows* 10 implementa un mecanismo de :ref:`control de accesos DAC
<control-dac>` basado en reglas |ACL|\ s.

Para el sistema de archivos |NTFS| las reglas se definen en los recursos
(archivos o directorios), se aplican sobre un usuario o grupo, y niegan o
conceden una serie de permisos. Por supuesto, sobre un mismo recurso pueden
definirse varias reglas. Además, existe el concepto de :dfn:`regla heredada`
que es una regla que se define sobre un directorio, pero que, además de afectar
al propio directorio, afecta recursivamente a todos los recursos contenidos
dentro de él.

Una regla |ACL| es aplicable a la acción de un usuario cuando es pertinente al
usuario o a un grupo que contiene al usuario y los permisos que define afectan
a la acción.  Por ejemplo, "¿puede el usuario **X** crear un nuevo archivo en
su carpeta de *Imágenes*?" implica el permiso "Crear archivos regulares dentro
de un directorio" (que :ref:`se ha numerado como 6 más adelante <winperm>`).

Hagamos antes de empezar una serie de aclaraciones:

:dfn:`Regla explícita`
   Aquella que se ha definido directamente en el propio recurso.
:dfn:`Regla heredada`
   Aquella que el recurso recibe por herencia de un directorio que lo contiene
   (o que contiene al que lo contiene), etc.
:dfn:`Regla de concesión`
   Aquella que concede permisos.
:dfn:`Regla de denegación`
   Aquella que niega permisos.

La correcta comprensión y creación de permisos sobre recursos implica:

- Cómo crear usuarios y grupos, y cuáles son los usuarios y grupos
  predeterminados por el sistema (que se trató en el :ref:`epígrafe anterior
  <usu-windows>`).
- Cuando un recurso tiene definidas varias reglas de acceso, en qué orden se
  leen estas.
- Cuáles son los permisos que sobre los objetos permite definir el sistema
  y cómo otorgarlos a usuarios y grupos.

Al margen de las |ACL|, pueden definirse de forma centralizada permisos a
grupos y usuarios sobre determinadas acciones (p.e. el acceso al sistema) a
través de directivas de seguridad.

Precedencia
-----------
La precedencia de las reglas viene dada por lo siguiente:

#. Tiene precedencia cualquier *regla explícita* sobre cualquier *regla heredada*.
#. Dentro de cada grupo anterior, las *reglas de denegación* tienen precedencia
   sobre las *reglas de concesión*.

Poniendo estas ideas en una tabla:

.. table:: Precedencia de |ACL|\ s en |NTFS|
   :class: ntfs-acl

   +-------------+------------+
   | Ubicación   | Carácter   |
   +=============+============+
   | Explícitas  | Denegación |
   |             +------------+
   |             | Permisión  |
   +-------------+------------+
   | Implícitas  | Denegación |
   |             +------------+
   |             | Permisión  |
   +-------------+------------+

.. seealso:: Para una explicación más exhaustiva, puede consultar `este
   artículo de ntfs.com <https://www.ntfs.com/ntfs-permissions-acl-use.htm>`_.

.. _winperm:

Permisos
--------
Los permisos sobre archivos de un sistema |NTFS| se definen con |ACL|\ s, por
lo que podremos dar un determinado permiso a cualquier usuario o grupo definido
en el sistema. La complejidad, sin embargo, deriva de que hay muchísimos más de
tres permisos y de que estos se pueden conceder o no especificar, pero también
denegar explícitamente.  Confrontándolos con los tres permisos de *UNIX*, estos
son los permisos avanzados que permite definir *Windows* sobre |NTFS|:

**Ejecución**
   Como en los sistemas *UNIX*, significa:

   #. Acceder a un directorio o ejecutar un archivo regular que sea un
      programa.

**Lectura**
   En lo que indistintamente se denomina lectura en los sistemas *UNIX*, 
   *Windows* puede llegar a distinguir varias operaciones distintas:

   2. Leer el contenido de un archivo regular o de un directorio (en este último
      caso exclusivamente los nombres de los archivos que contiene)
   #. Leer cuáles son los :ref:`atributos de un archivo <win10-attrs>`.
   #. Leer cuáles son los atributos extendidos de un archivo, que son parejas
      nombre/valor equivalentes a lo que denominamos en *Linux* :ref:`atributos
      extendidos de usuario <xattr>`.
   #. Leer cuáles los permisos asociados a un archivo\ [#]_.

**Escritura**
   De nuevo, *Windows* distingue distintas operaciones de escritura:

   6. Crear archivos regulares dentro un directorio o modificar el contenido de
      un archivo regular
   #. Crear directorios dentro de un directorio o añadir contenido a un archivo
      regular sin alterar el contenido ya existente.
   #. Modificar los atributos extendidos de un archivo.
   #. Eliminar el propio archivo.
   #. Eliminar archivos dentro de un directorio (no aparece listado en archivos regulares).

**Otros**
   Hay, por último, tres permisos que en *UNIX* están asociados a
   :ref:`procesos privilegiados <privilegios>` por lo que sólo se podrán obtener
   si se dispone de las correspondientes :ref:`capacidades <capabilities-prof>`:

   11. Modificar los atributos de un archivo.
   #. Modificar los permisos.
   #. Tomar posesión (que, aunque sea más restringido, podemos asimiliar a
      "Cambiar el propietario")

   .. note:: De ellos, el primero puede requerir algunas capacidades como
      (*CAP_LINUX_INMUTABLE* o *CAP_SYS_RESOURCE*); el segundo, que por defecto
      lo disfruta el propietario del archivo, *CAP_FOWNER*; y el último,
      *CAP_CHOWN*, que no disfruta nadie\ [#]_.

Estos 13 permisos atómicos\ [#]_, junto al de "Control total" (tenerlos todos),
son los permisos que pueden definirse a través de la interfaz de "Permisos
avanzados". Sin embargo, *Windows* permite la definición de **6** permisos
principales que incluyen a uno o varios de estos permisos atómicos y que además
se solapan entre sí:

#. *Control total*, que implica los 13 permisos atómicos.
#. *Lectura*, que implica todos los permisos englobados de lectura.
#. *Lectura y ejecución*, que añade a los de lectura el permiso de ejecución.
#. *Mostrar el contenido de la carpeta*, que es el equivalente al anterior
   para directorios.
#. *Escritura*, que implica los permisos de escritura, excepto los dos de
   eliminación, así como poder leer permisos.
#. *Modificación*, que implica todos los permisos de lectura, ejecución y
   escritura, excepto, si se aplica sobre un directorio, el de eliminar los
   archivos que contiene.

.. table:: Tabla resumen de permisos en Windows
   :class: win-perm

   +----------------------+---+---------------+--------------------+--------------+
   |                      | E |    Lectura    |   Escritura        |  Otros       |  
   |                      +---+---+---+---+---+---+---+---+---+----+----+----+----+
   |                      | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
   +======================+===+===+===+===+===+===+===+===+===+====+====+====+====+
   | Control total        | X | X | X | X | X | X | X | X | X | X  | X  | X  | X  |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Lectura              |   | X | X | X | X |   |   |   |   |    |    |    |    |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Lectura y ejecución  | X | X | X | X | X |   |   |   |   |    |    |    |    |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Mostrar carpetas     | X | X | X | X | X |   |   |   |   |    |    |    |    |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Escritura            |   |   |   |   | X | X | X | X |   |    | X  |    |    |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Modificación         | X | X | X | X | X | X | X | X | X |    | X  |    |    |
   +----------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+

La razón por la que se puede denegar un permiso es, precisamente, debida al
solapamiento de los permisos. Por ejemplo, un determinado usuario puede tener
*control total* sobre un archivo, excepto la capacidad de cambiarle el
propietario, porque se concedió el permiso de "Control total" y se denegó el de
Cambiar el propietario ("Tomar posesión").

.. rubric:: Herencia

Los permisos pueden definirse sobre el propio archivo o venir heredados de su
directorio padre (que a su vez podía heredar del suyo y así precedentemente). En
principio, cuando se define una |ACL| para un directorio se puede especificar
que la regla sea heredable. Por otra parte, también es posible en un archivo
renunciar a esa herencia convirtiendo la regla en propia y eliminándola. Esta es
la única forma de alterar o quitarla ya que la regla, en realidad, no está
definida en el propio archivo, sino en un directorio antecedente.

.. _win10-permefect:

.. rubric:: Permisos efectivos

Para saber qué permisos efectivos tiene un usuario sobre un recurso, hay que
agregar todas las reglas que le son aplicables, sabiendo que si hay
contradicción entre dos reglas en la definición de un permiso, debemos tener en
cuenta la precedencia antes señalada. Por ejemplo, supongamos que existen en un
recurso las siguientes reglas para el usuario "Usuario" que pertenece al grupo
"Usuarios":

.. table:: Permisos efectivos
   :class: aplreglas-aclwin

   +----------+------+----------+-------------------------------------------------------+
   |          |      |          | Permisos                                              |
   | Entidad  | Tipo | Carácter +---+---+---+---+---+---+---+---+---+----+----+----+----+
   |          |      |          | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
   +==========+======+==========+===+===+===+===+===+===+===+===+===+====+====+====+====+
   | Usuario  | Con. | Heredada |   | O | O |   |   | O |   |   |   | O  | O  |    |    |
   +----------+------+----------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Usuarios | Den. | Heredada |   | X |   |   |   | X | X |   |   |    |    |    | X  |
   +----------+------+----------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Usuario  | Con. | Propia   | O | O |   | O | O |   | O |   | O | O  |    | O  | O  |
   +----------+------+----------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Usuarios | Con. | Propia   | O |   |   |   |   | O | O |   |   |    | O  |    |    |
   +----------+------+----------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Usuarios | Den. | Propia   | X |   |   |   |   |   | X |   |   |    |    |    |    |
   +----------+------+----------+---+---+---+---+---+---+---+---+---+----+----+----+----+
   | Permisos efectivos         | X | O | O | O | O | O | X | X | O | O  | O  | O  | O  |
   +----------------------------+---+---+---+---+---+---+---+---+---+----+----+----+----+

Hemos ordenado de menos a más precedente las reglas y, como se ve, es
irrelevante que esté definida para "Usuario" o para el grupo "Usuarios": en
cualquier caso, le son aplicables a "Usuario". Hemos notado, además, la
denegación con una "X" y la concesión con una "O". La última fila es el
resultado de agregar el conjunto de las cinco reglas. Hay, sin embargo, un
permiso (el **8**) para el que ninguna de las reglas define nada. En ese caso,
ante la ausencia de una definición expresa, el permiso se considera denegado. 

.. _win10-pseudousuarios:

.. rubric:: Pseudousuarios

Al definir reglas |ACL| es posible asignárselas a pseudousuarios que, en
realidad, no existen, sino que representan a un usuario actuando en el sistema:

``SYSTEM``
   representa al propio sistema operativo cuando realiza operaciones.

``CREATOR OWNER``
   es el propietario del archivo. Puede tener interés definir una regla asociada a
   este pseudousuario para una carpeta y como heredable.
   
``INTERACTIVE``
   representa al usuario que en ese momento tiene sesión abierta y está
   interactuando con el sistema.

.. _win10-attrs:

.. rubric:: Atributos

Los archivos en |NTFS| tienen, al margen de los permisos, una serie de
atributos, algunos derivados de su propia naturaleza, y otros que son aplicables
por quien tenga permisos para ello:

.. table::
   :class: win-attr

   ================== ========= ============== ================================================
    Nombre            Código    Ajustable       Descripción
   ================== ========= ============== ================================================
    ReadOnly          1         Gráfico         Sólo lectura.
    Hidden            2         Gráfico         Oculto.
    System            4         Consola         Es archivo de sistema.
    Directory         16         \-             Es un directorio.
    Archive           32        Gráfico         Modificado desde el último respaldo.
    Compressed        2048      Gráfico\ [a]_   El archivo está comprimido.
    NotContentIndexed 8192      Gráfico         El servicio de indexación no indexa el archivo.
    Encrypted         16384     Gráfico\ [a]_   El archivo está cifrado.
   ================== ========= ============== ================================================

.. seealso:: Para información más extensa sobre cuáles todos los atributos y su
   significado consulte `esta documentación de Microsoft
   <https://docs.microsoft.com/en-us/dotnet/api/system.io.fileattributes?view=netframework-4.8>`_
   y para saber cómo alterarlos a través de la *PowerShell* su valor, consulte
   `este desaparecido artículo
   <https://web.archive.org/web/20100105052819/http://www.cmschill.net/stringtheory/2009/05/02/bitwise-operators/>`_.

Directivas de seguridad
-----------------------
Las :dfn:`directivas de seguridad` permiten configurar aspectos relacionados con
la seguridad del sistema. Se accede a ellas mediante el programa
:program:`secpol.msc` o a través de las "Herramientas administrativas". Son
interesantes:

- *Directivas de cuenta*, dentro de las cuales puede establecerse la política
  contraseñas (longitud, caducidad, etc.)

- *Directivas locales*, dentro de las cuales se les puede asignar a usuarios y
  grupos, permiso para llevar a cabo ciertas tareas.

Directivas de grupo
-------------------
Las :dfn:`directivas de grupo` permiten habilitar o deshabilitar ciertos
elementos de *Windows*. Las que afectan a todos los usuarios pueden configurarse
a través de su editor :program:`gpedit.msc`. También se pueden aplicar las
directivas a usuarios concretos o conjuntos de usuarios (administradores/no
administradores) mediante el uso del programa :program:`mmc.exe` y eligiendo
como componente el "Editor de directivas de grupo".

.. seealso:: Puede ver cómo llevar a cabo esto último en `este tutorial
   <https://www.miprimoinformatico.es/configurar-directivas-locales-no-afecten-al-administrador-windows-10/>`_.

Monitorización
==============

Uso de recursos
---------------
A través del :program:`Administrador de tareas`, accesible a través del menú que
se presenta al pulsar :kbd:`Ctrl+Alt+Supr`, o directamente pulsado
:kbd:`Ctrl+Shift+Esc`, o ejecutando :command:`TaskManager.exe`, puede accederse
a la pestaña de **Rendimiento** donde el sistema proporciona información sobre
el aprovechamiento de distintos recursos (memoria, procesador, tarjeta de red).

Registro de eventos
-------------------

Gestión de procesos
===================
Para la *gestión de procesos* *Windows 10* proporciona el
:program:`Administrador de tareas`. Esta aplicación dispone de distintas
pestañas cada una de las cuales sirve para un propósito:

.. image:: files/taskmanager.png

* *Procesos* permite consultar los procesos en ejecución y cuáles son los
  recursos que consumen. Además, permite matarlos.
* *Detalles* enumera los procesos indicando cuál es el ejecutable.
* *Servicios* permite arrancar y parar servicios. Si el proceso que deseamos
  parar es un servicio, es preferible hacerlo usando esta pestaña.
* *Rendimiento* nos ofrece información sobre el consumo de |CPU|, memoria, etc.
* *Inicio* lista una serie de aplicaciones que se ejecutan automáticamente
  durante el arranque del sistema. Se permite deshabilitarlas.

Un tipo especial de procesos son los :dfn:`servicios`, procesos asociados a una
tarea que se desarrolla en segundo plano. Estas tareas normalmente son
recurrentes por lo que el sistema está preparado para que, por ejemplo, se
activen durante el inicio. Su gestión, por tanto, excede las prosibilidades del
:program:`Administrador de tareas` que nos permite únicamente cancelar
puntuaLMENTE UN PROCESO. Para llevar a cabo una gestión más exhaustiva y decidir
qué servicios se habilitan o deshabilitan, de manera que se levanten o no
automáticamente al iniciar *Windows* debe recurrirse al *gestor de servicios*.
al cual puede llegarse a través del :program:`Administrador de Equipos` o
directamente ejecutando :program:`services.msc`.

Gestión de recursos
===================
Discos
------
Puede llevarse a cabo a través de la "Administración de equipos" o directamente
a través de :command:`diskmgmt.msc`.

Impresoras
----------

Carpetas compartidas
--------------------
Para compartir carpetas con otros sistemas debemos hacer lo siguiente:

**Servidor**
   El sistema Windows que tiene la carpeta que queremos compartir actúa como
   servidor. En el debemos localizar la carpeta, y eligiendo "Propiedades" en el
   menú contextual que se abre al pinchar con el botón derecho, abrir la pestaña
   "Compartir":

   .. image:: files/compartir.png

   Ahí escogemos "Uso compartido avanzado..." lo que nos abrirá una ventana así:

   .. image:: files/usocompartido.png

   en la que debemos marcar "Compartir esta carpeta" y darle un nombre de red a
   la carpeta, que puede o no coincidir con el nombre que tiene en el sistema.
   En el ejemplo, se ha elegido uno distinto, lo que significa que la carpeta
   "Prueba" se verá al ser compartida a través de la red como
   "NombreCompartido".

   Hecho esto, se debe definir los permisos pulsando sobre "Permisos". Como se
   ve en la siguiente captura:

   .. image:: files/permisoscompartidos.png

   estos permisos son más simplificados que los :ref:`permisos sobre el sistema de
   archivos NTFS <winperm>` y sólo existen "Control total", "Lectura" y
   "Escritura". En principio, "Todos" tiene únicamente permisos de lectura, pero
   pueden añadirse más reglas ACL para cualquier usuario o grupo definido en el
   sistema. Lo importante es tener presente que, cuando se accede desde un
   cliente a la carpeta, se hará con la identidad de un usuario y los permisos
   que éste tenga serán los más restrictivos entre los permisos |NTFS| definidos
   sobre la carpeta y éstos permisos de compartición. Por tanto, aunque un
   usuario tenga "Control total" sobre la carpeta, si estos permisos de
   compartición no se han alterado y la única regla definida es la predefinida
   para "Todos", el usuario sólo tendrá permisos de lectura si accede al recurso
   compartido desde un cliente. Y, por la misma razón, si a un usuario
   determinado le damos en los permisos de compartición "Control total", pero no
   tiene permisos sobre la carpeta, el usuario no podrá acceder al recurso.

   .. warning:: Tenga cuidado si un usuario tiene permisos por pertenecer al
      grupo "Administradores" y haber una |ACL| en sus permisos |NTFS| referente
      a este grupo: los permisos no parecen tener efecto al compartirse.

**Cliente**
   Para acceder desde un cliente basta con usar la dirección
   ``\\\\IP.SERVIDOR\\NombreCompartido`` o
   ``\\\\NOMBRE.DE.RED\\NombreCompartido``. Si el cliente es un *Windows*,
   antes de acceder al recurso, deberá entrar en el "Administrador de
   credenciales" para especificar con qué usuario y contraseña desea acceder al
   recurso compartido.

.. include:: /guias/0222.som/99.ejercicios/06.winII.rst

.. rubric:: Notas al pie

.. [a] En realidad el atributo no es ajustable, pero la interfaz gráfica da la posibilidad de comprimir
   o cifrar el archivo, por lo que como efecto colateral se aplicará el atributo.
.. [#] La traducción al castellano del *Windows 10* refiere este permiso con el
   inexacto rótulo de "Permisos de lectura".
.. [#] Nadie, excepto el administrador, porque a fin de cuentas, las capacidades
   no son más que una estrategia para dividir los permisos omnímodos de *root*.
.. [#] Atómicos en el sentido de que no pueden descomponerse en otros más
   simples.

.. |NTFS| replace:: :abbr:`NTFS (NT File System)`
.. |CPU| replace:: :abbr:`CPU (Central Processing Unit)`
