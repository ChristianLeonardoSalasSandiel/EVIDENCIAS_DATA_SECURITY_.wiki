# BITÁCORA DE CLASES
## Apuntes:

### ### 18/01/2024

CIA TRIED
para que la información se considere segura necesita de 3 factores:
-Confidencialidad.
-Integridad.
-Disponibilidad.
como protegerse ante un ataque de ransomware:
-crear una copia de seguridad.
-encriptar disco duro, base de datos (seguridad por capas)
RIESGO: Probabilidad de que ocurra un evento que no estaba contemplado o era deseado.
ANALISIS DE RIESGO: Categorización de recursos disponibles; medir el impacto de la perdida del recurso más importante.
VULNERABILIDAD: Debilidad presente en un recurso que puede ser explotada por un agente malicioso.
Build WIth: detectar plugins, lenguaje de programación de back end construido en una pagina web.
CVE: muestra las vulnerabilidades de una herramienta.
![image](https://github.com/ChristianLeonardoSalasSandiel/EVIDENCIAS_DATA_SECURITY_/assets/54339839/219c33b1-a7d1-4606-8191-1883b2a4a3d9)

## 23/01/2024

Hack value= Valor de hack:
Es la noción entre hackers de que algo funciona, vale la pena o es interesante.
Objetivo de evaluación:
Un sistema, producto o componente TI que es identificado/sujeto a una evaluación de seguridad requerida.
Exploit:
Una forma definida de una brecha de seguridad de un sistema TI atraves de una vulneravilidad.
Ataque de día cero:
un ataque que explota las vulnerabilidades de las aplicaciones informáticas antes de que el desarrollador de software publique un parche para la vulnerabilidad.
Vulnerabilidad:
existencia de una debilidad en diseño o error de implementación que puede lead to an unexpected y eventos indeseados e inesperados en la seguridad del sistema.
Conexión en cadena:
Los piratas informáticos, que se salen con la suya con el robo de bases de datos, generalmente completan su tarea y luego retroceden para cubrir sus huellas destruyendo registros, Etc.
Autentificación:
Se refiere a la caracteristica de comunicacion, documento o dato que asegura la calidad de autentificación.
event- viwer:
registro de eventos en el sistema.
Non-repudiaton:
garantiza que ninguna parte puede negar que envió o recibió un mensaje mediante cifrado y/o firmas digitales o aprobó alguna información. Tampoco puede negar la autenticidad de su firma en un documento. (evitar que un usuario niegue la responsabilidad de una brecha de seguridad)
Sianem:
cualquier dispositivo en una red envia el registro de sus eventos a un sieaem.

## 01/02/2024
elasticsearh - opensearch para proyecto de seguridad de datos

DATOS SIGUNIFICATIVOS A RESCATAR EN VISUALIZADOR DE EVENTOS:
-fecha
-hora
-usuario
-IP
-recurso
-acción
pasar todos los eventos a logstash para normalizar los datos para posteriormente mandarlos a elasticsearch (Elasticsearch es un servidor de búsqueda basado en Lucene. Provee un motor de búsqueda de texto completo, distribuido y con capacidad de multitenencia con una interfaz web RESTful y con documentos)
el objetivo de esto es implementar un SIEM (La Administración de eventos e información de seguridad (SIEM) es una solución de seguridad que ayuda a las organizaciones a detectar amenazas antes de que afecten el negocio.
-retention policy: define la cantidad de tiempo que se mantienen el historial de los datos de eventos realizados (según la norma se descarta pasado un año).
kibana: herramienta para visualizar los datos.
clonar repositorio: en terminal: git repo (link)
cd docker -elk 
 
## clase 07/03/2024
Organigrama de tecnologias:
chief
Arquitect nv 1,2,3
Lead
Sr
Jr
Traineer

tema: arquitectura a 3 capas
Nivel de presentación
El nivel de presentación (frontend) es la interfaz de usuario y de comunicación de la aplicación, donde el usuario final interactúa con la aplicación. Su objetivo principal es mostrar información al usuario y recopilar datos de este. Este primer nivel se puede ejecutar en un navegador web como una aplicación de desktop o una interfaz gráfica de usuario (GUI). Los niveles de presentación web se suelen desarrollar utilizando HTML, CSS y JavaScript. Las aplicaciones de desktop se pueden escribir en una variedad de lenguajes, dependiendo de la plataforma.

Nivel de aplicación
El nivel de aplicación, también conocido como el nivel lógico o medio, es el núcleo de la aplicación. En este nivel, la información recopilada en el nivel de presentación se procesa, a veces contra otra información en el nivel de datos, utilizando la lógica empresarial, un conjunto específico de normas empresariales. El nivel de aplicación también puede añadir, suprimir o modificar datos en el nivel de datos. 

El nivel de aplicación normalmente se desarrolla utilizando Python, Java, Perl, PHP o Ruby, y se comunica con el nivel de datos mediante llamadas  API. 

Nivel de datos
El nivel de datos, a veces denominado nivel de base de datos, nivel de acceso a datos o backend, es donde se almacena y gestiona la información procesada por la aplicación. Este puede ser un sistema relacional de gestión de base de datos, tal como PostgreSQL, MySQL, MariaDB, Oracle, DB2, Informix o Microsoft SQL Server, o en un servidor de base de datos NoSQL como Cassandra, CouchDB o MongoDB. 

VCP (VIRTUAL PRIVET CLOUD):
sección aislada de forma lógica en AWS para gestionar los recursos en una red virtual que uno mismo define se asigna a una región especifica por cada subred.

Internet Gatwey: salida de internet para maquinas virtuales.
Una gateway NAT es un servicio de traducción de direcciones de red (NAT). Puede utilizar una gateway NAT para que las instancias de una subred privada puedan conectarse a servicios fuera de la VPC, pero los servicios externos no pueden iniciar una conexión con esas instancias.
1 nat gatwaey por cada instancia.

*Security Groups: Un grupo de seguridad controla el tráfico al que se permite llegar y dejar los recursos a los que está asociado. Por ejemplo, después de asociar un grupo de seguridad a una instancia de EC2, controla el tráfico de entrada y salida de la instancia.
*Acls: Una lista de control de acceso (ACL) de red permite o deniega el tráfico entrante o saliente específico en el nivel de subred. pueden permitir que un host acceda a una parte de la red y evitar que otro host acceda a la misma área. Filtran el tráfico según el tipo de tráfico.
