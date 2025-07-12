# Arquitectura de la app

La app cuenta con los siguientes componentes:
- App Mobile [expo, Typescript, GraphQL]
- Backend monolitico [NestJs, Typescript, GraphQL]
- Infraestructura [CDK, Docker, AWS]
- DB [Postgres]
- LLM [OpenAi]


## Infraestructura 
La aquitectura base de la app esta basado en un ECS, basa en EC2, donde se ejcutas las Taks que depositan en CloudWatch sus logs. Aparte de esto tenemos un ELB, un RDS, postgres, Y un ECR donde almacenamos las imagenes.

<img width="681" height="501" alt="ARQUITECTURA INFRA BASE (1)" src="https://github.com/user-attachments/assets/244368c3-ee3b-407f-b655-1889660ec0ea" />


