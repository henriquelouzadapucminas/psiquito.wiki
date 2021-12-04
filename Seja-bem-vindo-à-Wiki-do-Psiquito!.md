Nesta wiki iremos detalhar as tecnologias de inteligência artificial utilizadas nos serviços de nosso assistente virtual, o Psiquito. Este assistente virtual busca auxiliar pacientes e psicólogos com a Terapia Cognitivo Comportamental no contexto do isolamento social causado pela pandemia do novo coronavírus.

## Recomendador de Mudança de Hábitos - _FPGrowth_

O _Frequent Pattern Growth_ é um algoritmo de aprendizado de máquina que depende de um algoritmo previamente que será responsável por obter os aspectos mais relevantes para a nossa análise, algoritmo esse que é chamado de Apriori.

Feita essa primeira etapa, o _FPGrowth_ monta uma árvore de dependências, com a base de dados contendo os aspectos mais relevantes relacionados aos hábitos detectados do paciente. Tendo em memórias esses dados devidamente ordenados, faremos uma análise de sua relevância e correlação com os hábitos que melhor se encaixam em seu perfil comportamental.

![](https://camo.githubusercontent.com/e664cbf853b805a261f968eb5a67476ffe526c347bef44044ee74d005fad39f7/68747470733a2f2f7777772e736f66747761726574657374696e6768656c702e636f6d2f77702d636f6e74656e742f71612f75706c6f6164732f323031392f30392f46502d547265652e706e67)

_Fonte: https://medium.com/@abnersuniga7/encontre-padr%C3%B5es-nos-seus-dados-com-apriori-e-fp-growth-4a581ec1b22_

## Detector de Anomalias Comportamentais - SVM

Algoritmo implementado a partir da análise de uma base de dados previamente elaborada e revisada. Primeiramente, devemos traçar uma divisão entre os dados que melhor se distinguem dentre si no hiperplano. Dessa forma, utilizamos várias associações binárias dos dados para segregar os aspectos detectados dos pacientes por meio da assistente virtual.

Utilizando o hiperplano (plano que separa os dados em um gráfico) podemos determinar qual o nível de proximidade de determinadas tendências e quão próximas estão de comportamentos pouco salutares.

![](https://camo.githubusercontent.com/0e08556c130d543e26ae5a3093f7b4fe36e4087b1a63dc1a58735b1b71bc919e/68747470733a2f2f66696c65732e61692d706f6f6c2e636f6d2f612f65663331313063383563616162333137356132653037646537383038353463622e706e67)

_Fonte: https://towardsdatascience.com/support-vector-machine-svm-explained-58e59708cae3_

## Classificação de Sentimentos Através de Desenhos de Crianças - Redes Neurais Convolucionais
Trata-se de um algorimo onde analisamos uma determinada imagem e conseguimos atribuir peso a aspectos específicos. Com essa tecnologia é possível ensinar a máquina determinados padrões indicando, por exemplo, quais imagens é possível identificar um carro. Com um bom treinamento, a própria Inteligência Artificial será capaz de distinguir um carro eventualmente.

No caso da Psiquito, utilizamos a mesma capacidade de aprendizado para apresentar desenhos das crianças que utilizam a assistente para identificar sentimentos. Assim, podemos ser mais sensíveis e intencionais em abordagens com essas, podendo ser um importante aliado em terapia.

![1_s1bPfhOheIV-fLWaFuPK6g](https://user-images.githubusercontent.com/95512027/144693387-c7478458-6572-497a-9198-afcb5e13fb36.jpg)

_Fonte: https://medium.datadriveninvestor.com/how-artificial-intelligence-can-detect-emotions-in-childrens-drawings-4359cf51ab3d_

## Sobre o Produto
Psiquito se trata de um assistente virtual em formato de um simpático periquito. Seu custo estimado para o cliente final é de aproximadamente $60. Através de comandos de voz e fotografias, ele faz o diário cognitivo do paciente, registrando seus sentimentos e atividades. Esses dados, uma vez registrados no servidor, são usados no treinamento dos algoritmos de inteligência artificial citados acima. Psiquito é uma tentativa de amenizar os efeitos negativos do isolamento social da pandemia do coronavírus na terapia cognitivo comportamental, que se tornou ainda mais importante com a alta de casos de distúrbios comportamentais em tempos tão atípicos.

![image](https://user-images.githubusercontent.com/95512027/144693576-9174f262-879f-46b0-92f4-247e862b08b1.png)