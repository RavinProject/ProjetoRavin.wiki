# Sobre esta página

Na versão atual, serve mais para organizar o acúmulo dos nossos estudos em torno da arquitetura do projeto. Até o momento nos deparamos com vários desafios, como qual seria a melhor maneira de separar as **camadas**, como organizar suas **dependências** e como manter a construção do sistema utilizando princípios SOLID.

Como nosso projeto será eventualmente migrado para o Framework Spring, estamos considerando a arquitetura dele como modelo para a versão atual do projeto.

## Arquitetura Controller, Service, Repository no Spring Boot

Na maioria das aplicações Spring Boot, seguimos uma arquitetura em camadas:

1. **Controllers**: São os pontos de entrada da aplicação, responsáveis por:
- Tratamento de solicitações recebidas
- Validação de entradas do usuário
- Delegação da lógica de negócio aos **services**. 
Eles *não* devem conter lógica de negócio ou código de acesso a dados.

2. **Services**: Os services contêm a lógica de negócio. Eles geralmente dependem de repositories para recuperação e armazenamento de dados. *Não* devem tratar solicitações HTTP ou acessar diretamente o banco de dados. 
Seu papel é:
- Fazer cumprir regras de negócio
- Gerenciar transações
- Coordenar atividades entre diferentes repositories ou outros services.

3. **Repositories**: Os repositories são responsáveis pela lógica de acesso aos dados, interagindo diretamente com o banco de dados para operações CRUD. Eles *não* devem conter lógica de negócio ou tratar solicitações HTTP.

Na Injeção de Dependências, os Controllers dependem dos Services, e os Services dos Repositories. Em resumo:

- Controllers chamam Services
- Services chamam Repositories

### Exemplo em Java com Spring Boot

#### Controller

```java
@RestController
public class UserController {

    private final UserService userService;

    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.getUserById(id);
    }
}
```
#### Service
```java
@Service
public class UserService {

    private final UserRepository userRepository;

    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUserById(Long id) {
        return userRepository.findById(id);
    }
}
```
#### Repository
```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
}
```