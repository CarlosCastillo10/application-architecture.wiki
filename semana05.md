<h1 align="center">ESTILOS ARQUITECTÓNICOS</h1>

### ¿Qué es un estilo arquitectónico? :bookmark:
> <p align="justify"> Un estilo arquitectónico expresa un esquema de organización estructural fundamental para los sistemas de software ya que proporciona un conjunto de tipos de elementos predefinidos, especificando sus responsabilidades e incluyendo reglas y pautas para organizar la relación entre ellos.</p>

> <p align="justify">Los estilos se pueden utilizar durante el proceso de definición y diseño como paso previo a la implementación de la arquitectura. </p>

> ##### Beneficios:
>> <li align="justify"><strong>Reutilización:</strong> A nivel de diseño, cuando las soluciones son bien entendidas se pueden aplicar a nuevos problemas. A nivel de codificación, las implementaciones a nivel de componentes y el uso de estructuras se pueden compartir con otros estilos.</li>
>> <li align="justify"><strong>Comprensión:</strong> A nivel de diseño la representación y organización gráfica de elementos UML. A nivel de codificación la organización o modularidad del sistema. </li>
>> <li align="justify"><strong>Interoperabilidad:</strong> A nivel de codificación compatible con la estandarización de estilos y patrones. </li>

***

### Estilo basado en servicios :bookmark:
> <p align="justify">El estilo basado en servicios trata de implementar objetivos comunes cuando se reestructuran las arquitecturas monolíticas, ya que permiten la descomposición sin alterar los esquemas de las bases de datos y los puntos de integración existentes. Sigue una estructura distribuida en capas, es decir consta de una interfaz de usuario implementada por separado, servicios generales remotos implementados por separado y una base de datos monolítica.</p>

> <p align="center"><img src="https://i.imgur.com/dniLyqW.png" alt="SBA" height='400'/>
> <h6 align="center">Figura 1: Estructura  básica del estilo de arquitectura basada en servicios</h6>

> <p align="justify">El estilo basado en servicios impulsa una arquitectura con particiones de dominio, lo que significa que la estructura es impulsada por el dominio en lugar de la lógica de presentación o lógica de persistencia</p>

> ##### Ranking de principales características
>> | Característica     | Calificación                |
>> |------------------- | --------------------------- | 
>> | Elasticidad        | :star: :star:               | 
>> | Evolutivo          | :star: :star: :star:        |  
>> | Modularidad        | :star: :star: :star: :star: |   
>> | Escalabilidad      | :star: :star: :star:        |  
>> | Despliegue         | :star: :star: :star: :star: |
>> | Tolerancia a fallos| :star: :star: :star: :star: |
>> | Fiabilidad         | :star: :star: :star: :star: |
>> | Testabilidad       | :star: :star: :star: :star: |

***

### Estilo orientado a servicios :bookmark:
> <p align="justify">El estilo orientado a servicios tiene varios enfoques:</p>

>> <li align="justify"><strong>De negocio:</strong> Permite a las organizaciones satisfacer los cambios en las necesidades de la empresa, mediante la implementación de servicios web.</li>
>> <li align="justify"><strong>Tecnológico:</strong> Aumenta la flexibilidad simplificando a adaptación de los sistemas existentes, mejorando la productividad de procesos y la usabilidad de las aplicaciones.</li>
>> <li align="justify"><strong>Organización:</strong> Permite la consistencia en los procesos, ofrece rapidez de adaptación al cambio y mejora la cultura de servicio. </li>

> <p align="justify">La principal ventaja que ofrece, es que su activo principal no son las aplicaciones o sistemas si no los <b>Contratos</b> que expone y es que con una definición correcta de un contrato podríamos incluso cambiar el aplicativo por otro y nadie se diera cuenta.</p>

> <p align="center"><img src="https://i.imgur.com/cLr1Rur.png" alt="SOA" height='400'/>
> <h6 align="center">Figura 2: Esquema de comunicación del estilo orientado a servicios.</h6>

> ##### Ranking de principales características
>> | Característica     | Calificación                |
>> |------------------- | ----------------------------| 
>> | Elasticidad        | :star: :star: :star:        | 
>> | Evolutivo          | :star:                      | 
>> | Modularidad        | :star: :star: :star:        |  
>> | Escalabilidad      | :star: :star: :star: :star: |  
>> | Despliegue         | :star:                      | 
>> | Tolerancia a fallos| :star: :star: :star:        |
>> | Fiabilidad         | :star: :star:               | 
>> | Testabilidad       | :star:                      | 

***

### Microservicios :bookmark:
> <p align="justify">Es un enfoque para el desarrollo de una aplicación única como un conjunto de pequeños servicios, cada uno ejecutándose en su propio proceso y mecanismos ligeros de comunicación, a menudo un recurso de una interfaz de programación de aplicaciones (API) sobre protocolo de transferencia de hipertexto (HTTP). Estos servicios están construidos  alrededor de las capacidades del negocio y con independencia de despliegue e implementación totalmente automatizada.
</p>

> <p align="center"><img src="https://d32myzxfxyl12w.cloudfront.net/assets/images/article_images/c1de72bfea7d3fbb91a5d077973e8064639e36e3.gif?1547548062" alt="microservicios" height='400'/></p>
> <h6 align="center">Figura 3: Esquema de comunicación del estilo orientado a servicios.</h6>

> ##### Beneficios:
>> <li align="justify">Entrega contínua</li>
>> <li align="justify">Libre elección de tecnologías</li>
>> <li align="justify">Intensa modularización</li>
>> <li align="justify">Altamente mantenible</li>
>> <li align="justify">Débilmente acoplado</li>


> ##### Ranking de principales características
>> | Característica     | Calificación                       |
>> |------------------- | -----------------------------------| 
>> | Elasticidad        | :star: :star: :star: :star: :star: | 
>> | Evolutivo          | :star: :star: :star: :star: :star: |  
>> | Modularidad        | :star: :star: :star: :star: :star: |   
>> | Escalabilidad      | :star: :star: :star: :star: :star: |  
>> | Despliegue         | :star: :star: :star: :star:        |
>> | Tolerancia a fallos| :star: :star: :star: :star:        |
>> | Fiabilidad         | :star: :star: :star: :star:        |
>> | Testabilidad       | :star: :star: :star: :star:        |

***

### Referencias :books: 

> <li align="justify">J.D. (2009, 9 febrero). Architectural Styles. Shaping Software. <a href="https://shapingsoftware.com/2009/02/09/architectural-styles/">https://shapingsoftware.com/2009/02/09/architectural-styles/</a></li>
> <li align="justify">城里的月光_欧阳. (2020, 24 noviembre). Service-Based Architecture Style. jianshu. <a href="https://www.jianshu.com/p/0ae3ff1050ea">https://www.jianshu.com/p/0ae3ff1050ea</a></li>
> <li align="justify">Education I.C. (2021, 12 abril). SOA (Service-Oriented Architecture). IBM. <a href="https://www.ibm.com/cloud/learn/soa">https://www.ibm.com/cloud/learn/soa</a></li>
> <li align="justify">Education I.C. (2021b, junio 23). Microservices. IBM. <a href="https://www.ibm.com/cloud/learn/microservices">https://www.ibm.com/cloud/learn/microservices</a></li>