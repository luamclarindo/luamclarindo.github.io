---
title: "Audiovisuals"
date: 2026-11-30
layout: single
tags:
  - tdableton
  - touchdesigner
  - maxforlive
  - somax2
  - flowfal
  - claude
  - gemini
  - aicreativity
---

Já estava com esta curiosidade de ver o timbre do instrumento traduzido em efeitos visuais. Comecei manualmente no Max for Live, usando o FluCoMa para extrair alguns descritores de áudio, mas estava com alguma dificuldade. Eu havia decidido usar o próprio Jitter do Max para criar todo o sistema audiovisual no Ableton Live e no Max for Live. Foi então que fiz um prompt gigante para o Claude, explicando mais ou menos o que eu queria.

Minha ideia inicial era improvisar com um agente de IA, no caso o Somax2, e fazer com que os meus sons alterassem efeitos visuais específicos da minha webcam, enquanto os sons do agente alterassem outros efeitos, trazendo o agente improvisador também para o espectro visual. Fiquei surpreso com o fato de que o Claude gerou um código inteiro e pediu que eu simplesmente colasse aquilo no Max for Live. De imediato, isso gerou um patch que abria uma segunda tela de vídeo assim que eu abria o projeto do Ableton, com efeitos visuais aplicados à imagem da minha webcam.

No projeto, eu tinha duas tracks do Somax2, *Player* e *Influencer*, com um corpus de sons de cuíca. Para fazer os testes, também deixo um áudio de cuíca tocando na track *Player* antes de começar a tocar de fato. Enfim, o que aconteceu foi mágico, mas, infelizmente, o Max começou a dar crash. Também me senti um pouco mal pelo fato de nem saber direito o que estava acontecendo: qual coeficiente de áudio estava mapeado para qual efeito visual.

Um parêntese sobre a ideia de usar a webcam: fui influenciado por uma ópera do compositor Indioney Rodrigues em que a cantora Iria Braga usava uma câmera junto ao rosto, cuja imagem era projetada em um telão grande. Diferentemente de compositores audiovisuais que partem de ilustrações ou formas para criar vídeos e gerar efeitos visuais incríveis — basta digitar *TouchDesigner* no YouTube para encontrar alguns exemplos —, acho interessante a ideia de partir do próprio sensor de captura de vídeo que já temos incorporado ao computador. No caso do MacBook Air M2, temos uma super webcam à disposição.

Continuando com a ideia inicial, retomei minha experiência com o TouchDesigner, com o qual já havia trabalhado algum tempo atrás. Cheguei a fazer algumas performances em que meus movimentos no espaço também moviam objetos ou efeitos aplicados à minha própria imagem na projeção. O TouchDesigner demonstrou mais agilidade nesse processo.

Sobre o patch de Max for Live, tive uma ideia que, para quem usa Max, deve ser extremamente simples e óbvia, mas que, para mim, foi um momento eureca. Pensei em criar um patch que escalonasse os descritores de áudio e traduzisse os coeficientes em alguns knobs. Então, deixei o áudio da cuíca tocar, entrando em um objeto de extração de MFCC do FluCoMa, por alguns segundos. Copiei o *print* do console para ter uma noção de como os números se comportavam ao longo do tempo. Depois, resolvi enviar um prompt ao Gemini com essa ideia dos knobs e todos esses dados. Deu bem certo.

Agora, quando fecho o patch do Max, tenho quatro knobs com descritores do áudio se movendo em tempo real. Em vez de enviar esses dados para o TouchDesigner manualmente por OSC, lembrei do TDAbleton, que já faz essa conexão automaticamente. Muito mão na roda! Assim, consegui, de maneira bastante prática, fazer com que esses números referentes ao timbre chegassem ao TD. Bastaria, então, mapeá-los para efeitos visuais.

Foi quando comecei a perguntar ao Gemini e ao Claude algumas dicas de como criar algo mais complexo, pois gostaria de um trabalho mais *striking* e, como sou iniciante (sempre serei), tenho dificuldade para criar coisas mais elaboradas. Passei algumas horas mapeando os coeficientes para diversos parâmetros de visualização e testando com os áudios da cuíca (*Influencer* e *Player*), mas tudo começou a virar uma coisa irreconhecível.

Nesse momento, o trabalho visual se parece muito com pintar um quadro abstrato, pois é difícil saber exatamente o que você quer obter ao final. O processo é realmente experimental. Depois de um tempo batendo a cabeça, resolvi deletar todos os operadores visuais do TD e começar de novo, com uma caixa de efeitos para o *Player* e outra para o *Influencer*, respectivamente *HSV Adjust* e *Level*. Mapeei quatro coeficientes de MFCC do som do *Player* para uma caixinha e outros quatro para a outra, unindo as duas por meio de um *Composite* no modo *Multiply*, acho.

Finalmente — comecei na quinta-feira à noite, continuei na sexta e no sábado e terminei no domingo à noite —, peguei a cuíca e comecei a tocar com o agente, assistindo aos efeitos visuais. Achei muito interessante essa ideia, pois usei expressões para mapear os timbres às cores. É divertido ver o resultado surgir em tempo real. Ficou algo bem colorido, que deixo aqui também para quem quiser ver.

Esqueci de comentar que mantive a ideia de usar o celular preso à cuíca para manipular alguns efeitos e também uma ideia mais recente, em que um movimento específico atua na probabilidade de participação do agente. Ou seja, é como se eu conseguisse controlar o volume do meu parceiro de improvisação.

O mapeamento dos movimentos foi feito meio rapidamente, mas cheguei a algo interessante: com a cuíca ao centro, tenho apenas um pouco de reverb; quando giro para a esquerda, surgem efeitos mais radicais, como Redux e Shifter; quando giro para a direita, aumento o reverb e o decay, criando aquela cauda sonora mais longa. Quando levanto a cuíca, aumento a saturação e a participação do agente. Ainda preciso afinar melhor esses movimentos, mas o resultado ficou interessante.

Bem no final, tive a ideia de pegar as cores resultantes do vídeo e fazer com que elas alterassem os efeitos de reverb e drive do agente improvisador. Senti que seria interessante permitir que minha parceira de IA tivesse seus efeitos modificados de uma maneira mais autônoma.

Acho interessante essa ideia de compor, no meu caso, de uma maneira que foge à ideia de escrever uma partitura para outra pessoa tocar. Todo o design do instrumento e do sistema interativo, usando IA para a programação criativa, assim como a ideia de viabilizar que, enquanto toco a cuíca, eu possa criar um momento mais contemplativo, somente com o reverb, e outro mais radical, com os outros efeitos, faz parte da composição.

É como preparar a cama para a improvisação — neste caso, com um agente. Há muitas possibilidades sonoras, algumas mais reativas, outras mais interativas, mas sempre com muitas surpresas, o que torna a experiência dinâmica. A cereja do bolo acaba sendo a parte visual, com os efeitos incríveis do TouchDesigner, mesmo que simples por enquanto.

Segue o link do experimento resultante, que gravei usando o OBS:

[Assistir ao experimento no YouTube](https://www.youtube.com/watch?v=kjQDGd4KY_I)
