# 📅 Horário Escolar

Aplicação web para organização de horários escolares, desenvolvida como Projeto Integrador para a Etec Bento Quirino. Roda direto no navegador, sem login e sem servidor.

🔗 **Aplicação online:** [https://guilhermelacerdaoliveira.github.io/]
🔗 **Repositório:** [https://github.com/guilhermelacerdaoliveira/Cronograma-Academico]

---

## Integrantes

| Nome completo | RM |
|---|---|
| [Gabriel Vasconcelos Arcênio da Silva] | [20240373] |
| [Guilherme Lacerda Oliveira] | [20240510] |
| [Eduardo Henrique de Oliveira Santos] | [20240440] |

**Curso:** Desenvolvimento de Sistemas AMS — Etec Bento Quirino, Campinas/SP

---

## Descrição do projeto

No dia a dia escolar, muitos alunos têm dificuldade para acompanhar seus horários: o acesso ao horário nem sempre é prático, mudanças de aula e de sala são comunicadas de maneira informal, e aulas extras (como recuperações e reposições) são fáceis de esquecer.

O **Horário Escolar** é uma solução simples para esse problema. O aluno monta o próprio horário, visualiza a semana completa em uma grade e cadastra aulas extras, tudo pelo navegador, sem criar conta.

### Funcionalidades

- **Múltiplos horários:** é possível criar mais de um horário (por exemplo, "Escola — Manhã" e "Cursinho — Tarde") e alternar entre eles.
- **Configuração por horário:** cada horário tem seu próprio horário de início, duração das aulas, duração do intervalo e quantidade de aulas antes do intervalo.
- **Cálculo automático:** o sistema calcula o início e o fim de cada aula e posiciona o intervalo na grade.
- **Grade semanal:** visualização de segunda a sexta, com destaque para o dia atual.
- **Edição das aulas:** adicionar, renomear, remover e reordenar as matérias de cada dia.
- **Aulas extras:** cadastro de aulas fora do horário normal, com data, horário e opção de repetição semanal, exibidas na grade com cor diferente.
- **Exportar e importar:** o horário pode ser salvo em arquivo JSON e importado em outro dispositivo ou por outro colega.
- **Dados locais:** tudo fica salvo no navegador, sem necessidade de internet para usar.

---

## Objetivos

**Objetivo geral:** oferecer aos alunos da Etec Bento Quirino uma ferramenta prática para organizar, visualizar e compartilhar seus horários de aula.

**Objetivos específicos:**

- Permitir a visualização clara do horário semanal.
- Reduzir a dependência de comunicação informal sobre horários e aulas extras.
- Permitir que o aluno mantenha mais de um horário (escola, cursinho, etc.).
- Funcionar sem login e sem custo de infraestrutura.
- Permitir o compartilhamento de horários por arquivo.

**Resultado esperado:** alunos mais organizados, com acesso rápido ao horário e às aulas extras em uma ferramenta simples de usar.

---

## Metodologia

O desenvolvimento foi feito de forma incremental:

1. **Levantamento do problema:** identificação das dificuldades de organização de horários no ambiente escolar.
2. **Planejamento:** definição do escopo, das telas e da estrutura de dados, priorizando simplicidade e funcionamento sem servidor.
3. **Versão base:** criação das telas de início, visualização e edição, com armazenamento local e importação/exportação.
4. **Evolução por ciclos:** adição de múltiplos horários, cálculo automático de horários e intervalos, e aulas extras.
5. **Interface:** definição do layout e da identidade visual, com a estilização feita pelos colegas da equipe.
6. **Testes:** testes manuais das funcionalidades e correção de erros.
7. **Publicação:** deploy da aplicação online para avaliação.

---

## Tecnologias utilizadas

### Linguagens e ferramentas

- **JavaScript:** lógica da aplicação
- **React:** construção da interface em componentes
- **Vite:** ambiente de desenvolvimento e build
- **HTML e CSS:** estrutura e estilização
- **Git e GitHub:** versionamento e hospedagem do código

### Banco de dados / armazenamento

A aplicação **não utiliza banco de dados em servidor**. Foi uma decisão de projeto: como o objetivo é ser simples e funcionar sem login, os dados são guardados no próprio navegador do usuário, usando o **`localStorage`**, em formato JSON.

Isso traz privacidade (os dados não saem do dispositivo), funcionamento offline e custo zero de infraestrutura. Para compartilhar horários, o sistema exporta e importa arquivos JSON usando `FileReader` e `Blob`.

### Inteligência Artificial

- **Claude (Anthropic):** usado como apoio no desenvolvimento, ajudando no planejamento da estrutura, na geração e revisão de código, na depuração de erros e na documentação. O código foi revisado, testado e integrado pela equipe.

---

## Ambiente de implementação (deploy)

| Item | Descrição |
|---|---|
| **Hospedagem** | GitHub Pages |
| **Link da aplicação** | [https://guilhermelacerdaoliveira.github.io/] |
| **Linguagens e tecnologias** | JavaScript, React, Vite, HTML e CSS |
| **Ambiente de execução** | Navegador web (a aplicação roda 100% no lado do cliente) |
| **Infraestrutura** | Site estático, sem servidor próprio e sem banco de dados externo |
| **Serviços externos** | Nenhum necessário para o funcionamento. Apenas as fontes são carregadas do Google Fonts, e sem elas a aplicação usa a fonte padrão do sistema |

---

## Como executar localmente

```bash
cd projetopw
cd horario-escolar
npm install
npm run dev
```

Depois abra:

```
http://localhost:5173
```

Para gerar a versão de produção:

```bash
npm run build
```

---

## Organização do projeto

```
src/
├── App.jsx          # Controla a navegação entre as telas
├── main.jsx         # Ponto de entrada
├── index.css        # Estilos globais
├── components/      # Telas e componentes (Home, ScheduleView, Editor, Sidebar)
└── utils/
    ├── storage.js   # localStorage e cálculo dos horários
    └── fileUtils.js # Importação e exportação de arquivos
```

---

## Observações

Todos os dados ficam armazenados localmente no navegador, então não é necessário criar conta ou fazer login. Como o armazenamento é local, limpar os dados do navegador apaga os horários salvos, por isso vale exportar um arquivo de backup.