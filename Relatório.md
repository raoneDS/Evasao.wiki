# RELATÓRIO ENGENHARIA DE SOFTWARE  

***1.0 - Gestão de requisitos***  
  
O propósito do processo Gerência de Requisitos é gerenciar os requisitos do produto e dos componentes do produto do projeto e identificar inconsistências entre os requisitos, os planos do projeto e os produtos de trabalho do projeto.

***1.1 - Apresentação da necessidade do projeto***  
  
Este projeto surgiu para auxiliar o setor pedagógico do IFES – Campus Serra no mapeamento de todos os alunos do campus, pois através deste mapeamento o setor consegue fazer análises de quais alunos precisam de uma maior atenção na vida acadêmica, fazendo com que os fatores sociais sejam destacados e diminuídos através deste acompanhamento.

***1.2 - Especificação dos requisitos***  

R01: Renata, como pedagoga responsável pelo setor, quer visualizar os alunos no mapa por local onde moram, para que seja possível, se atentar aos alunos que moram muito longe.
      
R02: Renata, como funcionário do setor, gostaria de emitir relatórios com alguns tipos de filtros, para que ela não precise ficar utilizando sempre o Excel para listar alunos e fazer gráficos.   
  
R03:  

***1.3 - Rastreabilidade dos requisitos***  

Abaixo é apresentada a matriz de rastreabilidade dos requisitos do projeto, onde os requisitos da coluna (em vermelho) são dependentes dos requisitos da linha (em preto), ou seja, se houver alguma alteração em algum requisito da coluna em vermelho, os requisitos marcados são impactados em cascata.  

![](http://ap.imagensbrasil.org/images/Capturar0c3b7.jpg)


***1.4 – Diagrama de classes do domínio***  
![](http://ap.imagensbrasil.org/images/modelo_minimundo.jpg)


***2.0 – Projeto Detalhado***  

Nesta seção serão identificados padrões e tecnologias que serão utilizadas no projeto.
Abaixo o diagrama de classes que exemplifica a implementa

***2.1 – Diagrama de Classes do Projeto***  

![](http://ap.imagensbrasil.org/images/ClassDiagramEvasao.jpg)

***2.2 – Descrição da arquitetura de software***  
    
Por se tratar de um sistema que sempre irá responder as requisições dos usuários, por ter a característica de não ter muitos acessos simultâneos e por ter o ideal de retirar totalmente a camada de negocio do lado do cliente, a arquitetura escolhida, foi ***arquitetura em camadas.***

***2.3 – Descrição das tecnologias***  
  
Por se tratar de um sistema Web, o sistema será desenvolvido em linguagem de programação PHP, Javascript, html, CSS e banco de dados Postgree.

***2.4 – Telas do Sistema***  
Em breve.  

***2.5 – Gestão de Configuração***  
