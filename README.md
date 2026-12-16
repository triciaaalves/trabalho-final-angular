# 📋 Gestão de Atividades

Aplicação web para gerenciamento de tarefas, desenvolvida com Angular. O projeto utiliza um quadro no estilo Kanban para organizar atividades em diferentes etapas, permitindo acompanhar o andamento das tarefas de forma visual.

## 🎨 Prévia do projeto

![Quadro de atividades](./screenshots/tela-inicial.png)

![Cadastro de atividades](./screenshots/cadastro-atividade.png)

![Gerenciamento de usuários](./screenshots/gerenciamento-usuarios.png)

## ✨ Funcionalidades

- Organização de atividades em um quadro Kanban com três etapas: A fazer, Em andamento e Concluída.
- Movimentação de atividades entre as etapas por meio de arrastar e soltar.
- Cadastro, edição, listagem e exclusão de atividades.
- Definição de prioridade, categoria e data para as atividades.
- Cadastro, edição, listagem e exclusão de usuários.
- Associação de usuários às atividades.
- Consulta das atividades associadas a cada usuário.
- Armazenamento dos dados no navegador utilizando IndexedDB.

## 💻 Tecnologias

- Angular 19
- TypeScript
- HTML5
- CSS3
- Bootstrap 5
- Bootstrap Icons
- Angular CDK
- Dexie.js
- SweetAlert2

## ⚙️ Como executar localmente

**Pré-requisitos:** Node.js e npm instalados.

Clone o repositório:

```bash
git clone https://github.com/triciaaalves/trabalho-final-angular.git
```

Entre na pasta do projeto:

```bash
cd trabalho-final-angular
```

Instale as dependências:

```bash
npm install
```

Inicie o servidor de desenvolvimento:

```bash
npm start
```

Após iniciar, acesse no navegador:

```text
http://localhost:4200/
```

## 💾 Armazenamento de dados

O projeto utiliza o Dexie.js para trabalhar com o IndexedDB do navegador, armazenando informações de usuários, atividades e associações entre eles.
