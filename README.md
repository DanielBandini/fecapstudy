# FecapStudy 

Plataforma de apoio ao estudo desenvolvida como projeto acadêmico na FECAP, com foco em **Programação Orientada a Objetos**, integração com **API em C#** e persistência de dados em **MySQL**.

O sistema permite registrar sessões de estudo, acompanhar metas semanais, organizar trilhas de disciplinas e visualizar o progresso do aluno.

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

## Funcionalidades

- Registro de sessões de estudo em diferentes modalidades:
  - Pomodoro
  - Exercícios
  - Leitura

- Cálculo automático de XP de acordo com a atividade realizada.
- Definição e acompanhamento de meta semanal de estudos.
- Barra de progresso para visualizar o desempenho do aluno.
- Registro de sessões por horário.
- Organização de trilhas de disciplinas e cronograma semanal.
- Alertas simulados para responsáveis por e-mail ou SMS.
- Armazenamento e consulta das sessões em banco de dados MySQL.
- Funcionamento alternativo com armazenamento local em JSON caso o banco esteja indisponível.

## Conceitos de Programação Orientada a Objetos

O projeto aplica diferentes conceitos de POO no núcleo da aplicação:

| Conceito | Aplicação no projeto |
|---|---|
| **Abstração e Encapsulamento** | Classes como `Disciplina` e `MetaEstudo` utilizam atributos e comportamentos controlados. |
| **Herança** | `Usuario` é utilizado como base para `Discente`, `Responsavel` e `Administrador`. |
| **Polimorfismo** | Métodos como `calcularXp()`, `gerarFeedback()` e `gerarPainelResumo()` possuem comportamentos específicos conforme a classe. |
| **Sobrecarga** | `Discente.registrarEstudo()` aceita diferentes formas de chamada. |
| **Interfaces** | Uso de `INotificador` e `IExportavelJson` para definir contratos de comportamento. |
| **Associação** | Relação entre `Responsavel` e `Discente`. |
| **Agregação** | `TrilhaEstudo` organiza objetos do tipo `Disciplina`. |
| **Composição** | `PlanoEstudo` é composto por itens de cronograma. |
| **Dependência** | Serviços como `ServicoAlertaResponsavel` e `ClienteBackendEstudo` são utilizados por outras partes do sistema. |

## Arquitetura do projeto

O FecapStudy foi dividido em duas camadas principais:

**Frontend**  
Interface desenvolvida com HTML, CSS e JavaScript, responsável pela interação com o usuário e aplicação dos conceitos de POO.

⬇️

**API / Backend**  
Backend desenvolvido em C#, responsável pelo processamento das requisições e comunicação com o banco de dados.

⬇️

**Banco de Dados**  
MySQL utilizado para persistência das sessões de estudo, metas e demais informações da aplicação.

### Estrutura de pastas

```text
fecapstudy/
│
├── Frontend/
│   ├── index.html
│   ├── estilo.css
│   ├── classes.js
│   └── app.js
│
├── Backend/
│   ├── Source/
│   ├── BackendEstudoAPI.exe
│   ├── banco_estudo.sql
│   └── iniciar_backend.bat
│
└── README.md
```
## Como executar

### Pré-requisitos

Antes de iniciar, tenha instalado:

- MySQL ou XAMPP
- Um navegador atualizado
- Windows para execução do backend disponibilizado no projeto

### Executando o projeto

1. Clone o repositório:

```bash
git clone https://github.com/DanielBandini/fecapstudy.git
```

2. Acesse a pasta do projeto:

```bash
cd fecapstudy
```

3. Inicie o MySQL.

4. Entre na pasta `Backend` e execute:

```text
iniciar_backend.bat
```

5. Abra o arquivo:

```text
Frontend/index.html
```

em seu navegador.

> Caso o MySQL esteja indisponível, o sistema possui um modo alternativo de armazenamento local em JSON.

## Rotas da API

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/status` | Verifica o status da API e da conexão. |
| `POST` | `/api/sessoes` | Registra uma nova sessão de estudo. |
| `GET` | `/api/sessoes` | Retorna as sessões de estudo cadastradas. |
| `POST` | `/api/metas` | Salva ou atualiza a meta semanal. |
| `GET` | `/api/relatorio/{nome}` | Retorna o relatório de estudos do aluno informado. |

## Autor

**Daniel Bandini Grande**

Estudante de Análise e Desenvolvimento de Sistemas na FECAP.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Daniel%20Bandini-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-bandini-grande)
[![GitHub](https://img.shields.io/badge/GitHub-DanielBandini-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DanielBandini)
