---
title: ''
summary: ''
date: 2026-12-18
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      # Botão de download do currículo (arquivo no Google Drive).
      button:
        text: Baixar CV
        url: 'https://drive.google.com/uc?export=download&id=1_ZsqaLtV1eVZl_6SFsFID5JfP6UuzgNo'
      headings:
        about: Sobre mim
        education: Formação acadêmica
        interests: Interesses
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: markdown
    id: referencias
    content:
      title: Referências
      text: |-
        <div class="refs">
        {{< referencia nome="Carlos Alberto Ramos" cargo="Professor adjunto" inst="Departamento de Economia, Universidade de Brasília (UnB)" titulo="Doutor em Economia, Université Paris 13" vinculo="Orientador da monografia em Economia e coorientador da monografia em Engenharia de Produção. Orientador na monitoria de Tópicos Avançados em Economia Matemática e no projeto Taxa de Participação e Pandemia." email="carlosal@unb.br" url="https://economia.unb.br/carlos-alberto-ramos/" >}}
        {{< referencia nome="Michael Christian Lehmann" cargo="Professor associado" inst="Departamento de Economia, Universidade de Brasília (UnB)" titulo="Doutor em Economia, Paris School of Economics" vinculo="Professor da disciplina Economia do Setor Público (2º semestre de 2025)." email="clehmann@unb.br" url="https://economia.unb.br/michael-christian-lehmann/" >}}
        {{< referencia nome="Alexandre Andrada" cargo="Professor" inst="Departamento de Economia, Universidade de Brasília (UnB)" titulo="Doutor em Economia, Universidade de São Paulo (USP)" vinculo="Orientador na monitoria de História do Pensamento Econômico (1º semestre de 2026)." email="afsa@unb.br" url="https://economia.unb.br/alexandre-flavio-silva-andrada/" >}}
        {{< referencia nome="Geovana Lorena Bertussi" cargo="Professora associada" inst="Departamento de Economia, Universidade de Brasília (UnB)" titulo="Doutora em Economia, Universidade de Brasília (UnB)" vinculo="Orientadora na monitoria de Macroeconomia 1 (2022)." email="geovanalorena@unb.br" url="https://economia.unb.br/geovana-lorena-bertussi/" >}}
        {{< referencia nome="Lucas Conque Seco Ferreira" cargo="Professor" inst="Departamento de Matemática, Universidade de Brasília (UnB)" titulo="Doutor em Matemática, Universidade Estadual de Campinas (Unicamp)" vinculo="Orientador na tutoria de Introdução à Álgebra Linear (desde abril de 2026)." email="lseco@unb.br" url="https://mat.unb.br/index.php/pessoas/docentes/41-lucas-c-seco-ferreira" >}}
        {{< referencia nome="Lucas Ferreira Mation" cargo="Coordenador-geral de Ciência de Dados e Tecnologia da Informação" inst="Instituto de Pesquisa Econômica Aplicada (Ipea); professor no Instituto Brasileiro de Ensino, Desenvolvimento e Pesquisa (IDP)" titulo="Doutor (PhD), Harris School of Public Policy, University of Chicago; mestre em Economia, PUC-Rio" vinculo="Supervisor no IpeaData-Lab (desde maio de 2023) e orientador na monitoria de Métodos Quantitativos em Economia, no IDP (desde 2024)." email="lucas.mation@ipea.gov.br" url="https://www.ipea.gov.br/portal/quem-e-quem-cat/13684-coordenador-ger-ciencia-dados-tecnologia-informacao" >}}
        </div>
    design:
      columns: '1'
  - block: markdown
    id: pesquisa
    content:
      title: Pesquisa
      text: |-
        ### Monografias

        **[Anatomia da Desigualdade Brasileira](https://drive.google.com/file/d/1YGQHnc4LP0HLxlt6n5ImcGKpWy603-7o/view?usp=sharing)** (2026)<br>
        Ciências Econômicas, UnB. Orientador: [Carlos Alberto Ramos](https://carlosalberto.pro.br/novo/).<br>
        Investiga a estrutura da desigualdade de renda no Brasil entre 2012 e 2025, separando a parcela ligada às diferenças de renda média entre grupos raciais da dispersão dentro de cada grupo. Adapta a abordagem de Galor e Wainstock (2025) aos microdados da PNAD Contínua, com a decomposição dos índices de Theil T e L. Em 2025, cerca de 93% da desigualdade da renda do trabalho estava dentro dos grupos, embora o rendimento médio dos negros (pretos e pardos) fosse 40,7% inferior ao dos brancos (brancos e amarelos).<br>
        [{{< icon name="brands/github" >}}Códigos](https://github.com/luizmarioags/anatomia-desigualdade-pnad)

        **[Dinheiro na Mão é Vendaval? Desigualdade, Focalização e o Poder Distributivo dos Programas Sociais](https://drive.google.com/file/d/16viWVtFydZfjrbKGjPscwg_BLQwLOOg5/view?usp=sharing)**<br>
        Engenharia de Produção, UnB. Orientador: Reinaldo Crispiniano Garcia; coorientador: Carlos Alberto Ramos.<br>
        Analisa o papel distributivo do Bolsa Família e de outras transferências com microdados da PNAD Contínua, decomposição do índice de Gini por fontes de renda, indicadores de focalização e modelos de dados em painel com efeitos fixos.<br>
        [{{< icon name="brands/github" >}}Códigos](https://github.com/luizmarioags/TCC_PNAD_Git)

        ### Projeto de pesquisa

        **Taxa de Participação e Pandemia** (desde 2023)<br>
        Participação no mercado de trabalho brasileiro a partir da PNAD Contínua, considerando a pandemia e diferenças por gênero, raça, renda e escolaridade. Orientação: Carlos Alberto Ramos.

        ### Contribuições a publicações técnicas

        **[Uma estimativa de empresas e postos de trabalho diretamente atingidos pelas enchentes do Rio Grande do Sul em 2024](https://repositorio.ipea.gov.br/server/api/core/bitstreams/4e88a6df-c51b-4618-9da3-1ea69f1b61ca/content)**<br>
        Nota Técnica CGDTI nº 1, Ipea, 2024. Auxílio na revisão dos dados, registrado em nota de rodapé.

        **[50 anos de microdados da Rais: coleta, tratamentos operacionais e estatísticos e recuperação das bases históricas (1976–1984)](https://repositorio.ipea.gov.br/server/api/core/bitstreams/31914d7e-5eff-4ab5-84da-73b46a8130ae/content)**<br>
        Capítulo 3, de Lucas Ferreira Mation, no livro *A trajetória do emprego no Brasil: 50 anos de estatísticas por meio da Rais*, Ipea, 2026. Auxílio no processamento de dados, registrado nos agradecimentos.
    design:
      columns: '1'
  - block: collection
    id: projetos
    content:
      title: Projetos
      filters:
        folders:
          - projects
    design:
      view: article-grid
      columns: 2
      show_date: false
      show_read_time: false
      show_read_more: false
  - block: markdown
    id: notas
    content:
      title: Notas de aula
      text: |-
        ### Economia do Setor Público

        Quando, como e com quais instrumentos o Estado deve intervir na economia. As notas cobrem bem-estar e falhas de mercado (bens públicos, externalidades, assimetria de informação), redistribuição e combate à pobreza, tributação, escolha pública, corrupção e federalismo fiscal. Incluem também os métodos empíricos usados na avaliação de políticas, como painel, variáveis instrumentais, diferenças em diferenças e regressão em descontinuidade.

        **[Notas de aula da disciplina](https://drive.google.com/file/d/1tNrunUBqReyOhzuiLsZuv3UB8Pk5bzc3/view?usp=sharing)** (2º semestre de 2025)<br>
        Produzidas como aluno da disciplina do professor Michael Christian Lehmann, UnB.

        ### História do Pensamento Econômico

        A evolução do pensamento econômico da Belle Époque ao início dos anos 1990, com foco em macroeconomia. As notas passam pela revolução marginalista, o modelo clássico e a Lei de Say, a crise do entreguerras, Keynes e a síntese neoclássica, Hayek e o monetarismo de Friedman, os novos clássicos e os novos keynesianos.

        **[Notas de aula da disciplina](https://drive.google.com/file/d/13woKqQaz0kltok07Ft1hUz-KPZPFUWq4/view?usp=sharing)** (2º semestre de 2025)<br>
        Produzidas como aluno da disciplina do professor Alexandre Andrada, UnB.

        **[Novos Clássicos e Econometria](https://drive.google.com/file/d/1URqOpV_ZLO23SvgmKVQ6oqgEYGirZilJ/view?usp=sharing)** (1º semestre de 2026)<br>
        Nota da aula que ministrei como monitor da disciplina. Vai da origem da inferência estatística e da econometria (Galton, Frisch, Tinbergen, Haavelmo) à macroeconomia de Robert Lucas: expectativas racionais, Crítica de Lucas, séries temporais, cadeias de Markov, otimização dinâmica e modelos de ciclo real de negócios (RBC).

        ### Tópicos Avançados em Economia Matemática

        Notas produzidas como monitor do professor Carlos Alberto Ramos, UnB, com os fundamentos matemáticos da disciplina e aplicações à economia.

        **[Equações Diferenciais Ordinárias](https://drive.google.com/file/d/1GuXtcdxzMkWg2Y2NYz5ox25_vhdeE7P9/view?usp=sharing)** (1º semestre de 2026)<br>
        Classificação das EDOs, equações separáveis, equações lineares de primeira ordem (método do fator integrante) e transformada de Laplace. As aplicações em economia incluem o modelo de Solow, a dinâmica da dívida pública e o ajuste adaptativo das expectativas.

        **[Álgebra Linear: determinantes, autovalores e autovetores](https://drive.google.com/file/d/1SkXprnVFtHUZNVDQkMk3Or7EHwHnsM0u/view?usp=sharing)** (1º semestre de 2026)<br>
        Interpretação geométrica do determinante, autovalores e autovetores, polinômio característico, autoespaços e diagonalização, com exemplos resolvidos.
    design:
      columns: '1'
  - block: markdown
    id: divulgacao
    content:
      title: Divulgação em Economia
      text: |-
        - [Tudo em todo lugar ao mesmo tempo – Um retrato sobre a dualidade escolha-sacrifício](https://economiamainstream.com.br/artigo/tudo-no-mesmo-lugar-ao-mesmo-tempo-um-retrato-sobre-a-dualidade-escolha-sacrificio/), Economia Mainstream
        - [Por que a Democracia importa?](https://substack.com/home/post/p-162367369), Econocrítica
        - [Aula de fundamentos de Economia e Microeconomia](https://www.youtube.com/watch?v=-foRzjMJU7k&t=2s), [Liga de Mercado Financeiro da UnB](https://www.lmfunb.com/membros), 2021
    design:
      columns: '1'
  - block: markdown
    id: participacoes
    content:
      title: Participações
      text: |-
        ### Entrevistas na Mídia

        **[Trabalho, namoro e escola: pessoas autistas contam como lidam com desafios](https://www.correiobraziliense.com.br/cidades-df/2026/01/7307641-trabalho-namoro-e-escola-pessoas-autistas-contam-como-lidam-com-desafios.html)**<br>
        Correio Braziliense, 18 de janeiro de 2026. Reportagem de Vitória Torres.<br>
        Moradores do Distrito Federal falam sobre trabalho, educação e relacionamentos no espectro autista, ao lado de especialista e representantes do poder público. Na reportagem, conto minha experiência como assistente de pesquisa no Ipea e defendo uma inclusão profissional que vá além das cotas.
    design:
      columns: '1'
  - block: markdown
    id: producoes
    content:
      title: Outras Produções
      text: |-
        ### Produção Artística

        #### Trompetista

        ##### Orquestra Camaleônica Calango Careta

        ###### EPs e Singles {.grupo}

        <p class="obra">Funk Enredo <small>(single, 2025)</small></p>

        Gravado no 2º semestre de 2024 e lançado em 3 de março de 2025.<br>
        Compositor: Lázaro Lerbach

        <div class="flex flex-wrap gap-3 mb-12">
        {{< button url="https://open.spotify.com/album/5lO18qD8dsBsbJ5Zpaxq2s" text="Spotify" icon="custom/spotify" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://www.deezer.com/album/727098371" text="Deezer" icon="custom/deezer" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://music.youtube.com/watch?v=0ephdvV4-xk" text="YouTube Music" icon="custom/youtubemusic" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Tropidurus cerratensis <small>(EP, 2024)</small></p>

        Gravado em Brasília no 2º semestre de 2023 e lançado em 2 de março de 2024.

        1. **O Contrato**<br>Compositor: Carlos Eduardo Rodrigues Veloso
        2. **Magrela**<br>Compositor: Carlos Eduardo Rodrigues Veloso
        3. **Fissura**<br>Compositor: Bruno de Amorim Maciel
        4. **Pizzarolla**<br>Compositor: Carlos Eduardo Rodrigues Veloso
        5. **Receita Bem Gostosa (Nham Nham)**<br>Compositor: Igor da Costa Arsky
        6. **Samba Pisado**<br>Compositores: Carlos Eduardo Rodrigues Veloso e Renê Cosac

        <div class="flex flex-wrap gap-3">
        {{< button url="https://open.spotify.com/album/6NFIrJlmOT81B2TOm2e2Yc" text="Spotify" icon="custom/spotify" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://www.deezer.com/album/551399852" text="Deezer" icon="custom/deezer" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://music.youtube.com/playlist?list=OLAK5uy_m1G9cv0OQQ3_YsBoBLdpo-lzatb6Nh92E" text="YouTube Music" icon="custom/youtubemusic" new_tab="true" style="outline" rounded="full" />}}
        </div>

        ##### Concertos

        ###### Escola de Música de Brasília (EMB) {.grupo}

        <p class="obra">Con Cierto Cubano <small>(Brasília, 23 de janeiro de 2026)</small></p>

        Big Band do 47º CIVEBRA, Curso Internacional de Verão de Brasília.<br>
        Regência: Joaquín Betancourt Jackman

        **Repertório**

        1. **A Puerto Padre**<br>Compositor: Emiliano Salvador
        2. **Chan Chan**<br>Compositor: Compay Segundo (Francisco Repilado)
        3. **O Que Será**<br>Compositor: Chico Buarque
        4. **La Danza del Güije**<br>Compositor: Joaquín Betancourt Jackman
        5. **Vereda Tropical**<br>Compositor: Gonzalo Curiel
        6. **Ao Maestro Joaquín**<br>Compositor: Robson Pereira
        7. **Mi Amor Fugaz**<br>Compositor: Benny Moré
        8. **Claudia**<br>Compositor: Chucho Valdés
        9. **Obsesión**<br>Compositor: Pedro Flores
        10. **Guarachi Guaro**<br>Compositores: Chano Pozo e Dizzy Gillespie

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=X4sN94wNQI4&t=1167s" text="Assistir no YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="conjunto">Big Band da EMB</p>

        Trompete 3 e Trompete 4.<br>
        Regência: Adriana Braga

        <p class="obra">Concerto das Big Bands e Super Band da EMB <small>(14 de abril de 2026)</small></p>

        **Repertório**

        1. **Easy to Love**<br>Compositor: Cole Porter<br>Arranjo: Sammy Nestico
        2. **All the Things You Are**<br>Compositores: Jerome Kern e Oscar Hammerstein II<br>Arranjo: Adriana Braga
        3. **Contessa**<br>Composição e arranjo: Lennie Niehaus
        4. **Sir Duke**<br>Compositor: Stevie Wonder<br>Arranjo: Michael Philip Mossman

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=T7wwnV_l-co" text="Assistir no YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://drive.google.com/file/d/1XBgnIZ0wzqyHsHDKT7aq6cymCYfAC6aV/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concerto das Big Bands e Super Band da EMB <small>(19 de maio de 2026)</small></p>

        **Repertório**

        1. **Sir Duke**<br>Compositor: Stevie Wonder<br>Arranjo: Michael Philip Mossman
        2. **Contessa**<br>Composição e arranjo: Lennie Niehaus
        3. **Easy to Love**<br>Compositor: Cole Porter<br>Arranjo: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley de Boogie Wonderland (Allee Willis e Jon Lind), Let's Groove (Maurice White e Wayne Vaughn) e Sing a Song (Maurice White e Al McKay)<br>Arranjo: Paul Murtha

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/15rknl224RSWcC67XCpz0oPlt06TqDA8B/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concerto das Big Bands e Super Band da EMB <small>(25 de junho de 2026)</small></p>

        **Repertório**

        1. **Earth, Wind and Fire Dance Mix**<br>Medley de Boogie Wonderland (Allee Willis e Jon Lind), Let's Groove (Maurice White e Wayne Vaughn) e Sing a Song (Maurice White e Al McKay)<br>Arranjo: Paul Murtha
        2. **All the Things You Are**<br>Compositores: Jerome Kern e Oscar Hammerstein II<br>Arranjo: Adriana Braga
        3. **A Gentle Touch**<br>Composição e arranjo: Paul Clark
        4. **Contessa**<br>Composição e arranjo: Lennie Niehaus
        5. **Sir Duke**<br>Compositor: Stevie Wonder<br>Arranjo: Michael Philip Mossman

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1s_onDnayjBoEgbJLOHYKShmqAhSvv5Zt/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concerto das Big Bands e Super Band da EMB <small>(22 de setembro de 2026)</small></p>

        **Repertório**

        1. **Contessa**<br>Composição e arranjo: Lennie Niehaus
        2. **A Gentle Touch**<br>Composição e arranjo: Paul Clark
        3. **Sweet Georgia Brown**<br>Compositores: Ben Bernie, Maceo Pinkard e Kenneth Casey<br>Arranjo: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley de Boogie Wonderland (Allee Willis e Jon Lind), Let's Groove (Maurice White e Wayne Vaughn) e Sing a Song (Maurice White e Al McKay)<br>Arranjo: Paul Murtha

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1RSqwe_q8RswlfrlxS-DWCSvYXAiiBh2p/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concerto em Homenagem a Malu Matos <small>(27 de outubro de 2026)</small></p>

        **Repertório**

        1. **Earth, Wind and Fire Dance Mix**<br>Medley de Boogie Wonderland (Allee Willis e Jon Lind), Let's Groove (Maurice White e Wayne Vaughn) e Sing a Song (Maurice White e Al McKay)<br>Arranjo: Paul Murtha
        2. **Sweet Georgia Brown**<br>Compositores: Ben Bernie, Maceo Pinkard e Kenneth Casey<br>Arranjo: Sammy Nestico
        3. **Cantaloupe Island** (como solista)<br>Compositor: Herbie Hancock<br>Arranjo: Mike Kamuf

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=RxiJz0ETazU&t=5094s" text="Assistir no YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://drive.google.com/file/d/18yyBs3BM8myfc4aqNN94JR8G3Vhwj7Uc/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Apresentação das Big Bands e da Super Band da EMB <small>(1º de dezembro de 2026)</small></p>

        **Repertório**

        1. **Cantaloupe Island** (como solista)<br>Compositor: Herbie Hancock<br>Arranjo: Mike Kamuf
        2. **A Gentle Touch**<br>Composição e arranjo: Paul Clark
        3. **Sweet Georgia Brown**<br>Compositores: Ben Bernie, Maceo Pinkard e Kenneth Casey<br>Arranjo: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley de Boogie Wonderland (Allee Willis e Jon Lind), Let's Groove (Maurice White e Wayne Vaughn) e Sing a Song (Maurice White e Al McKay)<br>Arranjo: Paul Murtha
        5. **A Big Band Christmas II**<br>Medley de Here Comes Santa Claus (Gene Autry e Oakley Haldeman), Santa Claus Is Coming to Town (J. Fred Coots e Haven Gillespie), Have Yourself a Merry Little Christmas (Hugh Martin e Ralph Blane) e Auld Lang Syne (tradicional escocesa)<br>Arranjo: Carl Strommen

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1AIfNAgp2jwqoMbYSeGmAfNYQLH4hbjRX/view" text="Programa (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>
    design:
      columns: '1'
---
