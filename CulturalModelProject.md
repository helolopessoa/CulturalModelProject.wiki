# A Culture Model Enhancement Project: First‐Person and Virtual Reality Gaming Simulation
## Descrição

O "Culture Model Enhancement Project" foi trabalho de conclusão de curso para a Pontifícia Universidade Católica do Rio de Janeiro, defendido e aprovado em 05/01/2023, orientado pelo professor Bruno Feijó. O projeto consiste em uma experiência gamificada programada em ambiente Unity (C#) para hospedar um ambiente de testes de reações emocionais para personagens não-jogáveis de acordo ações do usuário/jogador. 

Este ambiente foi feito para fim de comparar e testar as respostas emocionais provenientes dos modelos de simulação emocional e cultural funcionando em conjunto, podendo assim ser utilizado futuramente para pesquisas de testes com usuários, assim como por graduandos das cadeiras de design, engenharia de computação e ciência da computação interessados em possivelmente continuar o projeto.


A criação de lógica e código do modelo cultural sem a adição de Lógica Fuzzy foi publicado na SBGames 2020 pelo Dr. Luiz Fernando Bicalho, o paper pode ser lido em: https://www.sbgames.org/proceedings2020/ComputacaoFull/210071.pdf.

A criação de lógica e código do modelo emocional foi publicado na SBGames 2017 pelo professor Augusto Baffa, o paper pode ser lido em: https://www.sbgames.org/sbgames2017/papers/ComputacaoFull/175357.pdf.

O trabalho propôs uma melhora em um modelo cultural que traz uma simulação emocional eficiente e verossímil influenciada por fatores culturais e de personalidade, baseado em modelos desenvolvidos no laboratório de inovação ICAD/VisionLab da PUC-Rio como prova parcial de conceito. A proposta inclui uma mudança nos modelos utilizando a adição de lógica fuzzy na resposta emocional. O projeto também inclui uma versão da experiência em VR.

Até última atualização, este projeto ainda está sendo atualizado e irá crescer com adição de outras metodologias/tecnologias para serem defendidas como dissertação de mestrado - (2024).

## Cenários de Projeto 
Abaixo se encontram quatro exemplos de possíveis cenários do projeto.
### Cenário Positivo 1
O usuário se encontra querendo comparar respostas emocionais entre dois personagens de mesma cultura e personalidade diferente. Este então, anda pelo mapa do game Future Falls para interagir com NPCs de mesma cultura e personalidade diferente. O jogador, dentre as possíveis interações presentes no jogo, opta por dar um item aos NPCs, e observa no HUD a saída emocional.
### Cenário Positivo 2
O usuário se encontra querendo comparar respostas emocionais em um mesmo NPC para duas . Este então, anda pelo mapa do game Future Falls para interagir com NPCs de mesma cultura e personalidade diferente. O jogador, dentre as possíveis interações presentes no jogo, opta por dar um item aos NPCs, e observa no HUD a saída emocional.
### Cenário Negativo 1
O usuário se encontra querendo comparar respostas emocionais entre dois personagens de cultura e personalidade igual. Este então, anda pelo mapa do game Future Falls para interagir com NPCs com estas características. O jogador, porém, nota que não há informação visual nem feedback sobre o tipo de personalidade do NPC.
### Cenário Negativo 2
O usuário se encontra querendo comparar respostas emocionais entre dois personagens de cultura e personalidade diferente para anotar os valores em sua pesquisa. Este então, anda pelo mapa do game Future Falls para interagir com NPCs com estas características. O jogador, dentre as possíveis interações presentes no jogo, opta por dar um item aos NPCs, e observa no HUD a saída emocional. Porém, ele nota que não há informação dos valores numéricos presentes no HUD de informações dos NPCs, nem sobre sua personalidade e nem sobre sua cultura.
## Documentação técnica do projeto

### Modelo do software

O software foi programado utilizando a lógica de um Game Manager central, com os cenários 3D e VR dividos em dois mapas diferentes no framework da Unity. Como mencionado anteriormente, ele foi programado em linguagem C#, exceto pela Lógica Fuzzy, que utiliza de uma API REST para fazer requisições à uma lib de fuzzy em python.

Fo utilizado o Flask, uma ferramenta desenvolvida para construir chamadas de API de forma simplificada. Criamos uma build em localhost para permitir trocas entre o Unity e a lógica do Scikit-Fuzzy, a lib de fuzzy em python. A emoção atual é enviada por meio de métodos POST para a API, que retorna o nome da emoção resultante como uma string através do método getter.

A primeira cena apresentada no jogo é a cena do Menu Principal, que permite ao jogador decidir qual experiência deseja jogar. As classes no código são nomeadas por suas próprias características, como Personalidade e Cultura, contêm os dicionários responsáveis pela definição de cada característica, como os fatores culturais e o modelo OCEAN.

A classe Emotion, no entanto, não é responsável por armazenar o dicionário de todas as emoções, mas sim por realizar os cálculos respectivos, como Emoção Atual, Nova Emoção e Emoção do Evento. Por isso, é a classe que chama a API Fuzzy. O dicionário para todas as emoções e suas ações relativas estão em AllEmotions.cs e ActionEmotion.cs. Todo o processamento relacionado às ações recebidas é feito na classe NPC. A classe ActionHUD cuida dos aspectos visuais e das possíveis ações de entrada. O modelo para a versão VR do jogo funciona da mesma forma que o modelo 3D, diferindo apenas na entrada das ações.

Abaixo, segue a modelagem do código para as partes em VR e 3D:

### Modelagem modo de jogo 3D
![3DProjectModelling(2)](https://github.com/user-attachments/assets/61b37305-19c7-42d2-80a6-d90843022718)
### Modelagem modo de jogo VR
![VRProjectModel](https://github.com/user-attachments/assets/43ac1fbe-1aee-4fe4-8028-a0588a02ab82)


## Manual de instruções
Possíveis ações dentro do jogo Future Falls:
> Movimentação: TECLAS WASD
>
> Falar rudemente: TECLA R                                                                                                                               
>
> Falar educadamente: TECLA P                                                                                                                            
>
> Roubar item: TECLA F                                                                                                                                   
>
> Roubar dinheiro: TECLA H
>
> Dar dinheiro: TECLA G
>
> Dar item: TECLA O 
>
> Ataque: MIRAR E CLICAR 


