Esta seção descreve os mecanismos de segurança e persistência de dados que garantem a integridade e a rastreabilidade das informações no sistema SADT.

---

## 🔍 1. Auditoria de Dados (Hibernate Envers)

Implementamos uma camada de auditoria automatizada que registra cada alteração feita nas entidades críticas do sistema. Utilizamos o **Hibernate Envers** customizado para identificar o autor da ação através do Keycloak.

### Estrutura da Entidade de Revisão
Cada mudança no banco de dados gera um registro na tabela `revinfo`, capturando o ID do usuário autenticado:

#### Implementação da Entidade de Revisão:

```java
@Entity
@Table(name = "revinfo") // Define a tabela que armazenará os metadados da auditoria
@RevisionEntity(UserRevisionListener.class) // Associa o Listener que captura o usuário da sessão
public class CustomRevisionEntity implements Serializable {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "rev")
    @RevisionNumber // Identificador único da revisão (incrementado automaticamente)
    private int id;

    @RevisionTimestamp // Armazena o exato momento (timestamp) da alteração
    @Column(name = "revtstmp")
    private long timestamp;

    @Column(name = "user_id") 
    // Campo customizado para armazenar o 'sub' (ID único) do Keycloak
    // Isso permite rastrear QUEM fez a alteração, mesmo em arquitetura de microsserviços
    private String userId; 

    // Getters e Setters para manipulação dos dados de auditoria
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public long getTimestamp() { return timestamp; }
    public void setTimestamp(long timestamp) { this.timestamp = timestamp; }

    public String getUserId() { return userId; }
    public void setUserId(String userId) { this.userId = userId; }
}

```

**Funcionamento:** Sempre que um registro é criado, editado ou excluído, o sistema vincula o ID do usuário da sessão atual à revisão, permitindo Auditoria Reversa completa.

### Modelo lógico de Auditoria
<img width="1218" height="1309" alt="academic_db_data - audit diagram" src="https://github.com/user-attachments/assets/a49c5feb-dc2e-4c52-8b2e-a3ebe3fd9891" />


---

## 📝 2. Estratégia de Logging

O monitoramento operacional é realizado através de logs estruturados no backend (Spring Boot):

* **Nível de Log:** Configurado como `INFO` para produção e `DEBUG` para desenvolvimento.
* **Logs de Segurança:** Todas as tentativas de acesso e falhas de autenticação são registradas pelo Keycloak.
* **Visualização:** Os logs podem ser consultados em tempo real via terminal:
    ```bash
    docker logs -f academic-service
    ```

---

## 💾 3. Política de Backup

Para garantir a continuidade do serviço e a recuperação de desastres, utilizamos a infraestrutura de backup gerenciada do **Easypanel**:

* **Frequência:** Backups automáticos diários do banco de dados PostgreSQL.
* **Retenção:** Mantemos as últimas versões para recuperação rápida (Point-in-Time Recovery).
* **Armazenamento:** Os dumps do banco de dados são armazenados de forma isolada do container da aplicação, garantindo que, mesmo em caso de falha no serviço, os dados acadêmicos permaneçam íntegros.
### Interface de gerenciamento de backup do Easypanel
<img width="851" height="543" alt="Captura de tela 2026-02-05 213210" src="https://github.com/user-attachments/assets/5a625cb7-5b63-4303-93af-0ba2ef6145eb" />


