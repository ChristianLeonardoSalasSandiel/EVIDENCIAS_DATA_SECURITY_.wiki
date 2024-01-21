# TAREAS SEGURIDAD DE DATOS
## Tarea #995 Investigar conceptos básicos de seguridad (CIA triad, Usability triangle, riesgo, MFA, vulnerabilidad, amenaza, impacto)

CIA TRIAD:
![image](https://github.com/ChristianLeonardoSalasSandiel/EVIDENCIAS_DATA_SECURITY_/assets/54339839/cd852fb2-0797-44f0-a7d1-967e7fc85464)

### El triángulo de la seguridad informática consta de: Confidencialidad, Integridad, Disponibilidad (CIA en inglés). Estos 3 pilares juntos se encargan de brindar una protección a la sensibilidad de los datos que se manejan.

# Confidencialidad
su objetivo es no permitir el manejo inadecuado de la información por terceros. Solo los usuarios autorizados pueden acceder a los recursos, datos e información.
Sabemos que la información debe viajar por un largo tramo denominado internet, pero si bien es cierto el tiempo es en milisegundos (para el usuario), siempre puede ser intervenido por alguien más. Para poder verificarlo se utilizan credenciales previamente establecidas, de esta forma solo se ubica su usuario y contraseña para acceder al recurso.
Para poder ofrecer a sus usuarios este tipo de confianza, se suelen utilizar técnicas de criptografía, que permiten verificar que solo la persona autorizada es quien está al otro lado de la comunicación, de esta forma evitando riesgos innecesarios, tales como Man in the Middle.

# Integridad
Solo los usuarios autorizados podrán modificar los datos cuando sea necesario. La finalidad de la integridad es asegurarse que:
La información esté completa.
No haya sufrido ningún tipo de modificación, es decir, lo que se envíe es lo que se debe recibir, ni más, ni menos.

Mediante estas técnicas, se pretende proteger la información de cambios de terceros. Si la confidencialidad se ha encargado de que el destinatario sea el correcto, la integridad debe asegurarse de que no sufra ningún tipo de alteración, por esta razón existen logs en los cuales se encuentra información de los usuarios de forma de auditoria, quien accedió, cuando y que hizo con el recurso.

# Disponibilidad
 Los datos deben estar disponibles para los usuarios cuando sea necesario. El recurso debe estar siempre a la disposición del usuario autorizado. Para esto la organización debe hacer una inversión en el hardware adecuado. Aplicar técnicas para realizar respaldo de la información, en el remoto caso de que suceda un imprevisto.

Los backups son esenciales dentro de la seguridad de la información, sin ellos la tarea de recuperar información sería prácticamente imposible. La cantidad de datos almacenadas depende de la magnitud de información que maneje la compañía, así como también que tan a menudo realizas respaldos informáticos.

### TRIANGULO DE USABILIDAD
![image](https://github.com/ChristianLeonardoSalasSandiel/EVIDENCIAS_DATA_SECURITY_/assets/54339839/b6136d24-20f9-4966-bfd0-ef571cedd728)
# FUNCIONALIDAD
Es la que se encarga y vela que el sistema sea funcional, que sirva, que cumpla con los requisitos para el cual fue creado.

# USABILIDAD
Se encarga y vela que los usuarios puedan usar el sistema de manera intuitiva, que sea fácil utilizar.

# SEGURIDAD
Mientras más se aumenta los niveles de seguridad, los niveles de usabilidad y funcionalidad se pueden ver perjudicados, hay que tomar estos dos laterales de este triángulo, el considerarlos a la hora de implementar o incrementar la seguridad y ver si afecta la funcionalidad o la usabilidad de un sistema.

# RIESGO
Se denomina riesgo a la posibilidad de que un sistema sufra un incidente de seguridad y que una amenaza se materialice causando una serie de daños. Para medir el riesgo de un sistema informático se debe asumir que existe una vulnerabilidad ante una amenaza. El riesgo es, por lo tanto, la probabilidad de que la amenaza se materialice aprovechando una vulnerabilidad existente.
# Vulnerabilidad
Se considera una vulnerabilidad a una debilidad propia de un sistema que permite ser atacado y recibir un daño. Las vulnerabilidades se producen de forma habitual por una baja protección contra ataques externos, falta de actualizaciones, fallos de programación, y otras causas similares.

A las [vulnerabilidades ](https://www.ambit-bst.com/blog/tipos-de-vulnerabilidades-y-amenazas-inform%C3%A1ticas)también se las conoce como agujeros de seguridad y tienen la ventaja de que pueden ser solventadas una vez sean descubiertas.
Una vulnerabilidad pone en riesgo los datos y sistemas de una empresa comprometiendo su integridad, privacidad y disponibilidad.
#Amenza
Una amenaza es la posibilidad de que un sistema vulnerable sea atacado y sufra daños. Las amenazas de un sistema informático provienen principalmente de ataques externos (malware, denegación de servicio o inyecciones SQL, entre otros), de no cumplir las políticas de seguridad (conectar dispositivos no autorizados a la red o utilizar contraseñas débiles) y de sucesos inesperados (como incendios o robos físicos, por ejemplo).

Podemos nombrar las amenazas más importantes a las que se enfrenta una infraestructura IT son:

> *Código malicioso. Estos ataques malware atacan dispositivos y servidores con el fin de robar información sensible, como datos bancarios o credenciales de acceso. Los ataques ransomware son una de las mayores amenazas hoy en día para los sistemas informáticos de las empresas.
> *Robo de identidad. Otra amenaza que pone en riesgo los sistemas de una organización es el phishing o robo de identidad. La amenaza consiste en engañar al usuario para que facilite de forma involuntaria sus credenciales de acceso a un tercero que las utilizará de forma fraudulenta.
> *Amenazas Persistentes Avanzadas. Las conocidas como APT (Amenazas Persistentes Avanzadas) son ataques coordinados que se dirigen a una empresa para robar sus datos. Son una de las amenazas más difíciles de detectar, ya que utilizan técnicas de ingeniería social.
> *Denegación de servicio. Los ataques DDoS son una amenaza que se cierne sobre servidores que pretenden ser colapsados enviándoles una enorme cantidad de peticiones (haciendo que no puedan atenderlas, e incluso que terminen cayendo).
> *Negligencia. Los usuarios suelen ser la mayor amenaza para un sistema informático. Los errores humanos y el no incumplimiento de las políticas y normas de seguridad de la empresa ponen en peligro los sistemas y los datos de la empresa.

# Impacto
El impacto de la seguridad de la información es la consecuencia de una violación de la política de seguridad de la información. Es el impacto que resulta de un ataque o intento de ataque a la postura de seguridad de la información de una organización. La evaluación de riesgos de una organización identifica los tipos y la magnitud de tales amenazas, así como su vulnerabilidad a ellas, dicha evaluación de riesgos debe incluir todas las violaciones de datos conocidas, las pérdidas u otros incidentes que hayan ocurrido en el pasado, pero también examinar las amenazas actuales a las que se enfrenta una organización.

## MFA
La autenticación multifactor (MFA) es un proceso de registro en varios pasos que requiere que los usuarios ingresen algo más de información que simplemente una contraseña. Por ejemplo, junto con la contraseña, los usuarios deberán ingresar un código que se envía a su correo electrónico, responder a una pregunta secreta o escanear una huella dactilar. Una segunda forma de autenticación puede ayudar a evitar el acceso no autorizado a una cuenta si la contraseña del sistema se ha visto expuesta.
>   *Reduce el riesgo de seguridad
>   *Permite iniciativas digitales
>   *Mejora la respuesta de seguridad 

![image](https://github.com/ChristianLeonardoSalasSandiel/EVIDENCIAS_DATA_SECURITY_/assets/54339839/a73953a9-7ba4-4207-aca3-ebb2d3cbdf14)















