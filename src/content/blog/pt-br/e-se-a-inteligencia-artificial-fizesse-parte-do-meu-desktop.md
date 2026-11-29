---
title: "E se a inteligência artificial fizesse parte do meu desktop?"
description: "Como a curiosidade sobre pequenos modelos de inteligência artificial me levou a desenvolver o GNOME Copilot, um assistente local, privado e integrado ao Linux."
pubDate: 2026-11-29
tags:
  - Linux
  - GNOME
  - Inteligência Artificial
  - Rust
  - Open Source
---

# E se a inteligência artificial fizesse parte do meu desktop?

Quem me conhece sabe que gosto bastante de Linux. Além de ser o sistema operacional que utilizo no meu dia a dia, é também um ambiente que me permite experimentar, personalizar e explorar diferentes maneiras de interagir com meu computador.

Recentemente, comecei a explorar algo que despertou bastante a minha curiosidade: pequenos modelos de inteligência artificial capazes de executar tarefas diretamente no dispositivo, sem depender de uma infraestrutura na nuvem.

Foi nesse processo que conheci a [Cactus Compute](https://cactuscompute.com/).

O que mais me chamou a atenção foi perceber que alguns de seus modelos ocupavam apenas algumas dezenas de megabytes. Algo muito diferente dos modelos de vários gigabytes que normalmente encontramos quando pesquisamos sobre inteligência artificial local.

E isso me fez pensar em uma possibilidade bastante interessante:

E se eu pudesse utilizar esses modelos para interagir com meu próprio sistema operacional?

Foi assim que surgiu o [GNOME Copilot](https://github.com/DouglasMai4/gnome-copilot).

## Uma inteligência artificial que vai além de conversar

Quando pensamos em inteligência artificial atualmente, é bastante comum associarmos essa tecnologia a uma interface de chat.

Escrevemos uma pergunta, recebemos uma resposta e, dependendo do que precisamos fazer, utilizamos aquela informação em outra aplicação.

Mas será que essa precisa ser sempre a nossa maneira de interagir com uma inteligência artificial?

No GNOME Copilot, a proposta é um pouco diferente.

Quero poder pedir ao meu computador que abra uma aplicação, altere o volume, ative o modo escuro ou encontre determinada configuração, sem precisar navegar manualmente por diferentes menus.

São tarefas relativamente simples e que, individualmente, talvez nem justifiquem o uso de uma inteligência artificial.

Mas o interessante está na possibilidade de criar uma maneira diferente de interagir com o sistema operacional.

Em vez de precisar saber exatamente onde determinada funcionalidade está, posso simplesmente expressar o que gostaria de fazer.

E tudo isso sem precisar enviar uma requisição para um servidor externo.

## Será que precisamos sempre de modelos tão grandes?

Uma das coisas mais interessantes desse projeto é explorar uma abordagem diferente para a utilização de modelos de inteligência artificial.

Estamos acostumados a acompanhar o lançamento de modelos cada vez mais capazes, com bilhões de parâmetros, grandes janelas de contexto e habilidades impressionantes.

Mas, para abrir o Firefox, será que realmente precisamos de um modelo capaz de resolver problemas matemáticos complexos ou escrever uma aplicação inteira?

No GNOME Copilot, utilizo três modelos diferentes da Cactus Compute:

- **Needle 3**, com aproximadamente 35 MB, responsável por interpretar solicitações e identificar ações.
- **Whistle**, com aproximadamente 17 MB, responsável pela transcrição de voz.
- **Mirage**, com aproximadamente 22 MB, responsável pela leitura de textos presentes na tela.

Cada modelo possui uma responsabilidade bastante específica.

O Needle não precisa entender imagens, assim como o Mirage não precisa decidir quais ações devem ser executadas no sistema.

Existe uma separação de responsabilidades que, curiosamente, se aproxima bastante de conceitos que já utilizamos no desenvolvimento de software tradicional.

Em vez de depender de um único modelo extremamente capaz, podemos combinar ferramentas especializadas para resolver um problema maior.

E talvez exista muito espaço para explorar essa abordagem em aplicações que utilizam inteligência artificial.

## Quando os modelos começam a trabalhar juntos

Uma das funcionalidades que considero mais interessantes no GNOME Copilot é a possibilidade de interagir com elementos que estão visíveis na tela.

Imagine que eu peça ao assistente para clicar em um botão chamado "Salvar".

O Needle interpreta minha solicitação e identifica que existe uma ação de clique a ser realizada. O Mirage analisa a tela e identifica onde aquele texto está localizado. A aplicação, por sua vez, utiliza essas informações para realizar a ação.

O Needle não precisa conhecer as coordenadas do botão, e o Mirage não precisa interpretar minha intenção.

Cada modelo resolve uma parte do problema.

Essa mesma abordagem permite encadear ações. Posso, por exemplo, pedir que o assistente abra as configurações do sistema e clique na opção de Bluetooth.

São pequenas interações, mas que demonstram possibilidades bastante interessantes quando começamos a combinar diferentes modelos com os recursos que o próprio sistema operacional oferece.

E existe um detalhe importante: as decisões sobre quais ações podem ser executadas continuam fazendo parte da aplicação. Operações sensíveis, como desligar o computador ou executar comandos no terminal, exigem confirmação.

A inteligência artificial interpreta a intenção, mas não precisa ter controle irrestrito sobre o sistema.

## Uma outra perspectiva sobre acessibilidade

Durante o desenvolvimento, comecei a pensar também sobre a possibilidade de interagir com o assistente utilizando a voz.

Inicialmente, podemos olhar para isso apenas como uma questão de conveniência. Afinal, falar uma solicitação pode ser mais confortável do que digitá-la.

Mas essa possibilidade também abre espaço para pensar em acessibilidade.

Uma pessoa com dificuldades motoras, por exemplo, poderia se beneficiar de uma maneira diferente de executar determinadas ações no computador.

Além de interpretar comandos por voz, o GNOME Copilot também permite utilizar a transcrição para ditar textos diretamente em outras aplicações e selecionar textos presentes na tela, inclusive em situações nas quais a própria aplicação não permite selecioná-los.

Ainda existem limitações. O modelo de transcrição utilizado, por exemplo, não oferece suporte ao português atualmente.

Mas considero interessante perceber como um projeto que envolve inteligência artificial pode explorar possibilidades que vão além de produtividade e automação.

Não tenho a pretensão de apresentar o GNOME Copilot como uma ferramenta de acessibilidade completa, mas acredito que existe um caminho bastante interessante a ser explorado nesse sentido.

## Explorando um ecossistema diferente

Outro aspecto interessante desse projeto é a oportunidade de trabalhar com tecnologias diferentes daquelas que utilizo normalmente.

O GNOME Copilot possui uma extensão para o GNOME Shell, um daemon desenvolvido em Rust, comunicação através do D-Bus e uma aplicação de preferências construída com GTK4 e libadwaita.

Boa parte da minha experiência profissional está relacionada ao desenvolvimento de aplicações web e serviços de backend.

Construir algo integrado diretamente ao ambiente desktop envolve um contexto diferente, com outras ferramentas, limitações e possibilidades.

Também estou explorando Rust, e esse projeto representa mais uma oportunidade de conhecer melhor a linguagem e seu ecossistema.

É uma das coisas que mais gosto em desenvolver projetos pessoais: poder experimentar tecnologias e ideias que talvez não encontrassem espaço na minha rotina profissional.

Nem sempre precisamos desenvolver algo com a intenção de transformá-lo em um produto. Às vezes, a própria experiência de construir já torna o projeto interessante.

## Privacidade como parte da arquitetura

Desde a proposta do GNOME Copilot, o processamento local é uma característica central do projeto.

As solicitações, gravações de voz e capturas de tela são processadas no próprio computador. A conexão com a internet é utilizada para baixar os modelos, e não para interpretar as solicitações do usuário.

Isso se torna especialmente relevante quando estamos construindo uma ferramenta capaz de visualizar informações presentes na tela ou acessar o microfone.

Não significa que toda aplicação de inteligência artificial precise funcionar localmente, nem que modelos pequenos sejam capazes de substituir modelos maiores em qualquer contexto.

Mas acredito que vale a pena questionar quando realmente precisamos enviar informações para uma infraestrutura externa.

Se conseguimos resolver determinado problema diretamente no dispositivo do usuário, por que não explorar essa possibilidade?

## Ainda há muito para explorar

O GNOME Copilot é um projeto recente e ainda está em evolução.

Existem limitações nos modelos, funcionalidades que podem ser aprimoradas e muitas possibilidades que ainda gostaria de explorar.

Uma delas é adicionar um modelo conversacional leve, permitindo que o assistente também responda perguntas, sem abandonar a proposta de funcionar localmente.

Mas, mais do que construir um assistente para Linux, esse projeto tem sido uma oportunidade de explorar uma maneira diferente de utilizar inteligência artificial.

Nem sempre precisamos do modelo mais poderoso, da maior infraestrutura ou da tecnologia mais complexa disponível.

Às vezes, precisamos apenas das ferramentas certas, trabalhando juntas para resolver um problema específico.

E talvez uma das coisas mais interessantes sobre o futuro da inteligência artificial não seja apenas o quanto os modelos serão capazes de fazer, mas também o quão próximos eles poderão estar de nós.

Se você tiver curiosidade sobre o projeto, o código está disponível no [GitHub](https://github.com/DouglasMai4/gnome-copilot). Toda contribuição, sugestão ou feedback é bem-vindo!
