# Sistema de Gestao das Olimpiadas (SGO)

Modelagem UML do Sistema de Gestao das Olimpiadas, desenvolvido como trabalho da disciplina de Projeto de Software.

O sistema coordena os diferentes aspectos de um evento olimpico: gerenciamento de competicoes, inscricoes de atletas, alocacao de locais para as provas e controle de resultados.

## Historias de Usuario

### US01 - Cadastrar Competicao
**Como** organizador, **quero** cadastrar uma nova competicao informando modalidade, data, horario e local, **para que** o evento esteja registrado no sistema e disponivel para inscricoes.

**Criterios de aceite:**
- O sistema deve exigir nome da modalidade, data, horario e local
- O sistema deve verificar conflito de horario no local selecionado antes de confirmar o cadastro
- A competicao cadastrada deve ficar com status AGENDADA

### US02 - Inscrever Atleta em Competicao
**Como** atleta, **quero** me inscrever em uma competicao especifica, **para que** eu possa participar e representar meu pais na modalidade escolhida.

**Criterios de aceite:**
- O atleta deve estar vinculado a um pais
- O atleta pode se inscrever em varias competicoes
- O atleta so pode representar um unico pais por modalidade
- O sistema deve validar a inscricao antes de confirmar

### US03 - Alocar Local para Competicao
**Como** organizador, **quero** alocar um local para uma competicao, **para que** cada prova tenha um espaco fisico definido sem conflitos de horario.

**Criterios de aceite:**
- O sistema deve verificar se o local esta disponivel na data e horario desejados
- Um local so pode abrigar uma competicao por vez
- Em caso de conflito, o sistema deve informar quais horarios estao ocupados

### US04 - Registrar Resultados
**Como** juiz, **quero** registrar os resultados de uma competicao finalizada, **para que** os atletas classificados em 1o, 2o e 3o lugares sejam oficialmente reconhecidos.

**Criterios de aceite:**
- So e possivel registrar resultados de competicoes com status FINALIZADA
- Devem ser registrados os tres primeiros colocados (ouro, prata e bronze)
- Cada resultado deve conter posicao, tempo e medalha correspondente

### US05 - Gerar Relatorio de Medalhas
**Como** membro do comite olimpico, **quero** gerar um relatorio de medalhas por pais, **para que** eu possa acompanhar o desempenho geral de cada nacao nos jogos.

**Criterios de aceite:**
- O relatorio deve listar todos os paises com pelo menos uma medalha
- Deve exibir a quantidade de medalhas de ouro, prata e bronze por pais
- A ordenacao padrao deve ser por total de ouros, depois pratas, depois bronzes

### US06 - Consultar Quadro de Medalhas
**Como** membro do comite olimpico, **quero** consultar o quadro geral de medalhas a qualquer momento, **para que** eu tenha visibilidade em tempo real do desempenho dos paises.

**Criterios de aceite:**
- O quadro deve refletir os resultados registrados ate o momento da consulta
- Deve ser possivel filtrar por modalidade ou por pais

### US07 - Gerenciar Modalidades
**Como** organizador, **quero** cadastrar e gerenciar as modalidades esportivas disponiveis, **para que** as competicoes possam ser vinculadas a modalidades especificas.

**Criterios de aceite:**
- O sistema deve permitir criar, editar e desativar modalidades
- Cada modalidade deve ter nome, tipo e descricao
- Nao deve ser possivel remover uma modalidade que tenha competicoes vinculadas

## Diagramas UML

### Diagrama de Caso de Uso
Modela os casos de uso principais do sistema e seus atores (Organizador, Atleta, Juiz e Comite Olimpico).

<img src="imagens/diagrama-de-caso-de-uso.png" alt="Diagrama de Caso de Uso" width="800"/>

### Diagrama de Classes
Representa a estrutura do sistema com as classes Competicao, Modalidade, Atleta, Pais, Local, Inscricao e Resultado, incluindo atributos, metodos e relacionamentos.

<img src="imagens/diagrama-de-classes.png" alt="Diagrama de Classes" width="800"/>

### Diagrama de Pacotes
Organiza as classes do sistema em pacotes por responsabilidade: competicoes, inscricoes, locais e resultados.

<img src="imagens/diagrama-de-pacotes.png" alt="Diagrama de Pacotes" width="800"/>

### Diagrama de Componentes
Modela os componentes do sistema (Interface de Usuario, Modulos de Negocio e Repositorio de Dados) e suas interacoes.

<img src="imagens/diagrama-de-componentes.png" alt="Diagrama de Componentes" width="800"/>

### Diagrama de Implantacao
Ilustra a arquitetura fisica do sistema, incluindo dispositivo do usuario, servidor de aplicacao (Tomcat), servidor de banco de dados (PostgreSQL) e os protocolos de comunicacao.

<img src="imagens/diagrama-de-implantacao.png" alt="Diagrama de Implantacao" width="800"/>

### Diagrama de Sequencia
Modela a interacao entre os atores (Atleta, Organizador e Juiz) e o sistema nas tres funcionalidades principais: inscricao de atletas em competicoes (com validacao de pais por modalidade), alocacao de locais (com verificacao de conflito de horario) e registro de resultados (com atualizacao do quadro de medalhas). Evidencia a ordem das mensagens, fluxos alternativos de erro e operacoes realizadas.

<img src="imagens/diagrama-de-sequencia.png" alt="Diagrama de Sequencia" width="800"/>

## Estrutura do Repositorio

```
sgo/
├── README.md
├── codigos/
│   ├── diagrama-de-caso-de-uso.puml
│   ├── diagrama-de-classes.puml
│   ├── diagrama-de-pacotes.puml
│   ├── diagrama-de-componentes.puml
│   ├── diagrama-de-implantacao.puml
│   └── diagrama-de-sequencia.puml
└── imagens/
    ├── diagrama-de-caso-de-uso.png
    ├── diagrama-de-classes.png
    ├── diagrama-de-pacotes.png
    ├── diagrama-de-componentes.png
    ├── diagrama-de-implantacao.png
    └── diagrama-de-sequencia.png
```

## Tecnologias

- **PlantUML** para modelagem dos diagramas UML
- **Markdown** para documentacao
