---

# 🚀 UFRB Room Reservation System

> **Status:** Em desenvolvimento 🛠️

### 📌 Sobre o Projeto

Na **UFRB**, o processo de reserva de salas e laboratórios ainda enfrenta desafios burocráticos, muitas vezes exigindo deslocamento físico e processos manuais que atrasam o acesso de alunos a espaços de estudo e prática.

Este sistema foi idealizado para **descentralizar e agilizar** esse processo, permitindo que a reserva, a autorização (por parte dos professores/técnicos) e o controle de uso ocorram de forma 100% digital e rastreável.

---

### 🛠️ Stack Tecnológica

A escolha das tecnologias foca em escalabilidade, segurança e agilidade no desenvolvimento:

* **Runtime:** Node.js
* **Framework:** Express
* **Banco de Dados:** MongoDB (NoSQL)
* **Modelagem:** Mongoose
* **Segurança:** JSON Web Tokens (JWT) para autenticação e autorização
* **Interface:** Bootstrap 5
* **Comunicação:** Nodemailer (Notificações de reserva por e-mail)

---

### ⚙️ Funcionalidades Principais

* [ ] **Gestão de Acesso:** Cadastro diferenciado para Alunos, Professores e Técnicos.
* [ ] **Fluxo de Aprovação:** Alunos solicitam, professores responsáveis autorizam digitalmente.
* [ ] **Painel de Gestão:** Visualização de salas disponíveis e horários ocupados.
* [ ] **Notificações:** Alerta via e-mail sobre o status da solicitação.
* [ ] **Auditoria:** Histórico completo de quem usou qual sala e em qual horário.

---

### 📈 Metodologia e Aprendizado

Para garantir a qualidade e a independência no desenvolvimento, apliquei:

1. **Modelagem de Dados:** Criação de Diagrama Entidade-Relacionamento (DER) adaptado para Collections.
2. **Organização Ágil:** Uso de Kanban para gestão de tarefas e priorização de funcionalidades.
3. **Arquitetura:** Estrutura clara de pastas separando Rotas, Controllers, Models e Middlewares.

---

### 🚀 Como executar o projeto (Localmente)

1. **Clone o repositório:**
```bash
git clone https://github.com/SEU-USUARIO/ufrb-room-reservation-system.git

```


2. **Instale as dependências:**
```bash
npm install

```


3. **Configure as variáveis de ambiente (.env):**
Crie um arquivo `.env` na raiz e adicione:
```env
PORT=3000
MONGO_URI=seu_link_do_mongodb
JWT_SECRET=sua_chave_secreta

```


4. **Inicie o servidor:**
```bash
npm run dev

```
---

## 📝 Licença

Desenvolvido inicialmente em sala, somente o backend na materia banco de dados, e posteriormente, como projeto de aprendizado e prática. 🎓
