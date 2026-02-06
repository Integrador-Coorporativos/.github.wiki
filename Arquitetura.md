## Arquitetura baseada em microsserviços
Nosso sistema foi desenvolvido usando estratégias baseadas em arquitetura de microsserviços, com dois serviços principais que se comunicam atráves de mensageria com [RabbitMQ](https://www.rabbitmq.com/):

* Serviço de dados acadêmicos: academic-service Java Spring Boot

* Serviço de Processamento de Planilhas: import-and-report-service Java Spring Boot

* Aplicação web: React



### C1 (Contexto)

<img width="721" height="691" alt="C1(Contexto)-Página-1 drawio (1)" src="https://github.com/user-attachments/assets/334eafbc-9f5a-4d85-90a0-aade14b03ce9" />

***

### C2 (Container)

<img width="1871" height="700" alt="C2(Container) drawio (5)" src="https://github.com/user-attachments/assets/50cc1f87-3472-4632-aa46-e2b54a1c0b44" />
