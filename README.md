# Sistema de Doação de Alimentos

## Sobre o Projeto
Sistema completo para gerenciamento de doações de alimentos, desenvolvido para organizações beneficentes. Permite controlar cestas básicas, cadastrar beneficiados, registrar doações e gerar relatórios.

## Status do Projeto
**PROJETO CONCLUÍDO COM SUCESSO**

- Autenticação JWT em pleno funcionamento  
- Todas as funcionalidades implementadas e testadas  
- Gerenciamento completo de usuários (administração)  
- Interface responsiva e profissional  
- Sistema pronto para produção

## Funcionalidades

### Autenticação e Segurança
- Login seguro com JWT  
- Controle de acesso por papéis (usuário/admin)  
- Proteção de rotas e endpoints  
- Criptografia de senhas

### Gerenciamento de Cestas Básicas
- Criação e edição de cestas  
- Listagem com busca e filtros  
- Controle de distribuição

### Cadastro de Beneficiados
- Formulário completo com validações  
- Dados pessoais e socioeconômicos  
- Histórico de recebimentos  
- Controle de elegibilidade

### Sistema de Doações
- Registro detalhado das doações  
- Controle de tipos e quantidades de alimentos  
- Gestão de datas de recebimento e validade  
- Rastreamento de origem das doações

### Relatórios e Estatísticas
- Dashboard com resumo geral  
- Contadores em tempo real  
- Exportação de relatórios  
- Análises de distribuição

### Administração (somente para administradores)
- Criação de novos usuários  
- Gestão de permissões  
- Controle de acesso

## Tecnologias Utilizadas

**Backend**  
- Java 11+  
- Spring Boot 2.7+  
- Spring Security  
- JWT  
- H2 Database  
- Maven

**Frontend**  
- React 18  
- Vite  
- Tailwind CSS  
- JavaScript ES6+

## Estrutura do Projeto
```
food-donation-system/
├── backend/                 # Aplicação Spring Boot
│   ├── src/main/java/      # Código Java
│   ├── src/main/resources/ # Configurações
│   └── pom.xml            # Dependências Maven
├── frontend/               # Aplicação React
│   ├── src/               # Código React
│   └── package.json       # Dependências npm
├── docs/                  # Documentação completa
├── scripts/               # Scripts de automação
└── README.md              # Este arquivo
```

## Como Executar

**Pré-requisitos**  
Java 11 ou superior, Maven 3.6+, Node.js 16+, npm e Git.

1. Clone o repositório:
```bash
git clone https://github.com/Danielalves33147/DoaFacil-TAP-LAB2-.git
cd food-donation-system
```

2. Execute o backend:
```bash
cd backend
mvn clean install
mvn spring-boot:run
```
Backend disponível em: `http://localhost:8080`

3. Execute o frontend:
```bash
cd frontend
npm install
npm run dev
```
Frontend disponível em: `http://localhost:5173`

## Credenciais de Acesso
Usuário administrador padrão:

- Usuário: `admin`  
- Senha: `admin123`  
- Permissões: acesso completo

## Documentação
- **Relatório Final**: `docs/RELATORIO_FINAL.md`  
- **API Endpoints**: `docs/api/endpoints.md`  
- **Backend**: `docs/backend/README.md`  
- **Frontend**: `docs/frontend/README.md`

## Testes Realizados
- **Funcionalidade**: login, autenticação JWT, CRUD completo, navegação e geração de relatórios.  
- **Segurança**: controle de acesso por papéis, proteção de rotas e validação de tokens.  
- **Interface**: responsividade, usabilidade e feedback visual.

## Scripts Úteis

**Backend**
```bash
mvn clean compile     # Compilar projeto
mvn test              # Executar testes
mvn spring-boot:run   # Iniciar aplicação
```

**Frontend**
```bash
npm install  # Instalar dependências
npm run dev  # Modo desenvolvimento
npm run build # Build para produção
```

## Contribuição
Para melhorias ou adaptações:
1. Faça um fork do projeto  
2. Crie uma branch (`git checkout -b feature/NovaFeature`)  
3. Commit (`git commit -m 'Adiciona NovaFeature'`)  
4. Push (`git push origin feature/NovaFeature`)  
5. Abra um Pull Request

## Licença
Projeto sob licença MIT. Detalhes em [LICENSE](LICENSE).

## Contato
Para dúvidas ou suporte, entre em contato pelo GitHub.

---

*Sistema pronto para produção – Setembro/2025*
