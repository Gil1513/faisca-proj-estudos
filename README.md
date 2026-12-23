# Faísca

Jogo de plataforma que ensina **programação, robótica com Arduino e matemática** para crianças que nunca programaram. O robô Faísca atravessa mundos com máquinas paradas, e cada máquina só volta a funcionar com um circuito, um programa ou uma conta certa.

![Primeiro mundo do jogo, com o robô, uma máquina parada e blocos](imagens/jogo.png)

## O que tem no jogo

- **Mapa único:** o botão Continuar leva sempre à próxima etapa: máquina, construção, contas ou chefe.
- **Aventura:** 3 corações, bandeiras, molas, armas, superpoderes, salas secretas, uma cobra que guarda o túnel e 15 chefes.
- **Construção dentro das fases:** entre as máquinas há canteiros de obra. A criança programa cada etapa, e a lâmpada, o braço mecânico, o carro e outras 11 máquinas crescem no cenário e ajudam contra o chefe.
- **Missões do dia e medalhas:** o principal jeito de ganhar moedas.
- **Fases bônus:** cipós levam à Floresta Maluca e à Corrida da Música, onde o robô muda de corpo e de poder.
- **Hoje:** rotina curta com revisão espaçada, uma missão e uma historinha com contas para fazer em família.
- **Primeiros passos:** 6 máquinas diferentes, para quem está começando do zero.
- **Curso:** 14 unidades e 56 aulas, da primeira luz até escrever C++. Cada aula começa com uma historinha animada, e quem já sabe pode fazer a prova e pular a unidade.
- **C++ de verdade:** a criança completa, conserta e escreve código, com o erro explicado em português e a linha marcada. O programa roda no simulador do próprio jogo.
- **Área do adulto:** mostra, só no aparelho, o que a criança domina e onde trava.
- **Laboratório:** a criança puxa os fios com o dedo, monta o programa com blocos e vê o circuito funcionar. O código C++ para Arduino aparece pronto para usar no Tinkercad. Antes de ligar, o jogo pergunta o que vai acontecer, e os circuitos podem ser guardados em Meus inventos.
- **Oficina de projetos:** 21 projetos em 71 etapas, divididos em 7 fases que se abrem aos poucos: primeiras ordens, repetir e contar, decidir, carro, sensores, braço mecânico e robôs autônomos. Os blocos aparecem conforme são ensinados, e o simulador confere cada etapa.
- **Bancada livre:** 22 tipos de peça, entre elas joystick, visor, luz RGB, fita de luzes e sensores, com o código C++ gerado na hora.
- **Matemática:** 14 unidades e 140 lições, com exercícios que mudam a cada vez.
- **Calculadora com a Turma dos Números:** cada algarismo é um personagem que reage ao toque e entra em uma máquina que mostra a conta com blocos ou com saltos na reta. Ela também vira jogo, com combos, XP e chefe.
- **Loja:** 6.000 armas e 600 poderes, montados por tipo, poder especial, jeito e nível. O preço é uma conta à vista, e as moedas vêm do jogo e das lições.
- **Mina, loja e criação:** cavar, juntar peças e minérios, melhorar o robô e construir a própria fase.

| Oficina | Braço mecânico | Loja | Hoje | Floresta Maluca |
|---|---|---|---|---|
| ![Lista de projetos com braço e carros](imagens/oficina.png) | ![Braço levando um cubo para a caixa](imagens/braco.png) | ![Loja com um machado de gelo gigante montado pela criança](imagens/loja.png) | ![Rotina do dia com revisão, missão e desafio em família](imagens/hoje.png) | ![Fase bônus com montanhas e o robô em forma de macaco](imagens/floresta.png) |

| Laboratório | Calculadora | Jogo da calculadora | Curso |
|---|---|---|---|
| ![Circuito com LED aceso no laboratório](imagens/laboratorio.png) | ![Os personagens 5 e 7 no palco, prontos para fazer a conta](imagens/calculadora.png) | ![Um bug chega com uma conta para o robô resolver](imagens/jogo-calculadora.png) | ![Lista de unidades do curso](imagens/curso.png) |

| Mapa | Braço em construção | Historinha | C++ | Missões |
|---|---|---|---|---|
| ![Mapa com o botão Continuar e as etapas](imagens/mapa.png) | ![Canteiro de obra com o braço ganhando o ombro](imagens/obra.png) | ![Cena animada sobre repetir ordens](imagens/historinha.png) | ![Editor de C++ com a linha do erro marcada](imagens/cpp.png) | ![Missões do dia com prêmio para pegar](imagens/missoes.png) |

## O que se aprende

| Unidade | Assunto |
|---|---|
| 1 | Eletricidade |
| 2 | Tempo e repetição |
| 3 | Variáveis |
| 4 | Decisões |
| 5 | Som |
| 6 | Sensores |
| 7 | Movimento |
| 8 | Distância |
| 9 | Robô com rodas |
| 10 | Projetos finais |
| 11 | Funções |
| 12 | Listas |
| 13 | C++: completar e consertar |
| 14 | C++: escrever |

## Como foi feito

- HTML, CSS e JavaScript puros, com o jogo desenhado em Canvas e sem framework.
- Simulador próprio de circuitos e de programas de Arduino.
- App para Android 7 ou mais novo, em Java, com o jogo dentro dele. Funciona sem internet.
- O progresso fica guardado só no aparelho.

## Atualização automática

A pasta `atualizacao` guarda o conteúdo mais novo do jogo. O app procura aqui toda vez que abre, avisa no alto da tela e troca quando a pessoa toca em Atualizar ou na próxima abertura.

- `atual.txt` diz qual é a versão mais nova e traz a assinatura digital.
- `faisca-N.zip` é o conteúdo daquela versão.

O app confere a assinatura e recusa qualquer arquivo alterado. Se uma versão nova não abrir direito duas vezes, ele volta para a anterior. Por isso, não edite esses arquivos à mão, e nunca envie para cá a chave que assina.

## Este repositório

Aqui fica o pacote do jogo que o app baixa. O código do app para Android ainda não está publicado.

As fontes Baloo 2 e Atkinson Hyperlegible, que vão dentro do pacote, usam a licença SIL Open Font License 1.1. Arduino e Tinkercad são marcas de seus donos, e este projeto não tem ligação com eles.
