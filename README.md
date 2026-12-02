# User API — testes com JUnit e Mockito

API REST de usuários em Spring Boot usada como estudo prático de **testes automatizados**: testes unitários de service com Mockito e testes de camada web com JUnit 5.

## Stack

- Java 17 + Spring Boot
- Spring Data JPA + H2 (em memória)
- JUnit 5, Mockito e Spring Boot Test
- Maven

## Como rodar

```bash
./mvnw spring-boot:run   # sobe em http://localhost:8080
./mvnw test              # executa a suíte de testes
```

## O que este projeto demonstra

- Isolamento de dependências com mocks (Mockito)
- Testes de controller com `MockMvc`
- Uso de profile `local` para banco em memória
- Tratamento de exceções e validação de DTOs
