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
      button:
        text: Download CV
        url: 'https://drive.google.com/uc?export=download&id=1_ZsqaLtV1eVZl_6SFsFID5JfP6UuzgNo'
      headings:
        about: About me
        education: Education
        interests: Interests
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
      title: References
      text: |-
        <div class="refs">
        {{< referencia nome="Carlos Alberto Ramos" cargo="Assistant Professor" inst="Department of Economics, University of Brasília (UnB)" titulo="PhD in Economics, Université Paris 13" vinculo="Advisor of my Economics thesis and co-advisor of my Production Engineering thesis. Supervisor of my teaching assistantship in Advanced Topics in Mathematical Economics and of the Participation Rate and Pandemic project." email="carlosal@unb.br" url="https://economia.unb.br/carlos-alberto-ramos/" >}}
        {{< referencia nome="Michael Christian Lehmann" cargo="Associate Professor" inst="Department of Economics, University of Brasília (UnB)" titulo="PhD in Economics, Paris School of Economics" vinculo="Professor of the Public Sector Economics course (second semester of 2025)." email="clehmann@unb.br" url="https://economia.unb.br/michael-christian-lehmann/" >}}
        {{< referencia nome="Alexandre Andrada" cargo="Professor" inst="Department of Economics, University of Brasília (UnB)" titulo="PhD in Economics, University of São Paulo (USP)" vinculo="Supervisor of my teaching assistantship in History of Economic Thought (first semester of 2026)." email="afsa@unb.br" url="https://economia.unb.br/alexandre-flavio-silva-andrada/" >}}
        {{< referencia nome="Geovana Lorena Bertussi" cargo="Associate Professor" inst="Department of Economics, University of Brasília (UnB)" titulo="PhD in Economics, University of Brasília (UnB)" vinculo="Supervisor of my teaching assistantship in Macroeconomics 1 (2022)." email="geovanalorena@unb.br" url="https://economia.unb.br/geovana-lorena-bertussi/" >}}
        {{< referencia nome="Lucas Conque Seco Ferreira" cargo="Professor" inst="Department of Mathematics, University of Brasília (UnB)" titulo="PhD in Mathematics, University of Campinas (Unicamp)" vinculo="Supervisor of my tutoring in Introduction to Linear Algebra (since April 2026)." email="lseco@unb.br" url="https://mat.unb.br/index.php/pessoas/docentes/41-lucas-c-seco-ferreira" >}}
        {{< referencia nome="Lucas Ferreira Mation" cargo="General Coordinator of Data Science and Information Technology" inst="Institute for Applied Economic Research (Ipea); professor at the Brazilian Institute of Education, Development and Research (IDP)" titulo="PhD, Harris School of Public Policy, University of Chicago; Master's in Economics, PUC-Rio" vinculo="Supervisor at IpeaData-Lab (since May 2023) and of my teaching assistantship in Quantitative Methods in Economics at IDP (since 2024)." email="lucas.mation@ipea.gov.br" url="https://www.ipea.gov.br/portal/quem-e-quem-cat/13684-coordenador-ger-ciencia-dados-tecnologia-informacao" >}}
        </div>
    design:
      columns: '1'
  - block: markdown
    id: pesquisa
    content:
      title: Research
      text: |-
        ### Undergraduate theses

        **[Anatomia da Desigualdade Brasileira](https://drive.google.com/file/d/1YGQHnc4LP0HLxlt6n5ImcGKpWy603-7o/view?usp=sharing)** [Anatomy of Brazilian Inequality] (2026)<br>
        Economics, University of Brasília (UnB). Advisor: [Carlos Alberto Ramos](https://carlosalberto.pro.br/novo/).<br>
        Investigates the structure of income inequality in Brazil between 2012 and 2025, separating the share linked to differences in mean income across racial groups from the dispersion within each group. It adapts the approach of Galor and Wainstock (2025) to microdata from PNAD Contínua, Brazil's continuous national household survey, using the decomposition of the Theil T and L indices. In 2025, about 93% of labor income inequality was within groups, even though the average earnings of Black and Brown individuals were 40.7% lower than those of White and Asian individuals.<br>
        [{{< icon name="brands/github" >}}Code](https://github.com/luizmarioags/anatomia-desigualdade-pnad)

        **[Dinheiro na Mão é Vendaval? Desigualdade, Focalização e o Poder Distributivo dos Programas Sociais](https://drive.google.com/file/d/16viWVtFydZfjrbKGjPscwg_BLQwLOOg5/view?usp=sharing)** [Inequality, Targeting and the Distributive Power of Social Programs]<br>
        Production Engineering, UnB. Advisor: Reinaldo Crispiniano Garcia; co-advisor: Carlos Alberto Ramos.<br>
        Analyzes the distributive role of Bolsa Família and other transfers using PNAD Contínua microdata, the decomposition of the Gini index by income source, targeting indicators and panel data models with fixed effects.<br>
        [{{< icon name="brands/github" >}}Code](https://github.com/luizmarioags/TCC_PNAD_Git)

        ### Research project

        **Participation Rate and the Pandemic** (since 2023)<br>
        Participation in the Brazilian labor market based on PNAD Contínua, considering the pandemic and differences by gender, race, income and education. Advisor: Carlos Alberto Ramos.

        ### Contributions to technical publications

        **[Uma estimativa de empresas e postos de trabalho diretamente atingidos pelas enchentes do Rio Grande do Sul em 2024](https://repositorio.ipea.gov.br/server/api/core/bitstreams/4e88a6df-c51b-4618-9da3-1ea69f1b61ca/content)** [An estimate of firms and jobs directly affected by the 2024 floods in Rio Grande do Sul]<br>
        CGDTI Technical Note No. 1, Ipea, 2024. Assisted with data review, as acknowledged in a footnote.

        **[50 anos de microdados da Rais: coleta, tratamentos operacionais e estatísticos e recuperação das bases históricas (1976–1984)](https://repositorio.ipea.gov.br/server/api/core/bitstreams/31914d7e-5eff-4ab5-84da-73b46a8130ae/content)** [50 years of Rais microdata: collection, operational and statistical processing, and recovery of the historical databases (1976–1984)]<br>
        Chapter 3, by Lucas Ferreira Mation, in *A trajetória do emprego no Brasil: 50 anos de estatísticas por meio da Rais*, Ipea, 2026. Assisted with data processing, as noted in the acknowledgments.
    design:
      columns: '1'
  - block: collection
    id: projetos
    content:
      title: Projects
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
      title: Lecture notes
      text: |-
        The notes are written in Portuguese.

        ### Public Sector Economics

        When, how and with which instruments the state should intervene in the economy. The notes cover welfare and market failures (public goods, externalities, asymmetric information), redistribution and poverty reduction, taxation, public choice, corruption and fiscal federalism. They also include the empirical methods used in policy evaluation, such as panel data, instrumental variables, difference-in-differences and regression discontinuity.

        **[Course lecture notes](https://drive.google.com/file/d/1tNrunUBqReyOhzuiLsZuv3UB8Pk5bzc3/view?usp=sharing)** (second semester of 2025)<br>
        Written as a student in Professor Michael Christian Lehmann's course, UnB.

        ### History of Economic Thought

        The evolution of economic thought from the Belle Époque to the early 1990s, with a focus on macroeconomics. The notes cover the marginal revolution, the classical model and Say's Law, the interwar crisis, Keynes and the neoclassical synthesis, Hayek and Friedman's monetarism, the new classicals and the new Keynesians.

        **[Course lecture notes](https://drive.google.com/file/d/13woKqQaz0kltok07Ft1hUz-KPZPFUWq4/view?usp=sharing)** (second semester of 2025)<br>
        Written as a student in Professor Alexandre Andrada's course, UnB.

        **[New Classicals and Econometrics](https://drive.google.com/file/d/1URqOpV_ZLO23SvgmKVQ6oqgEYGirZilJ/view?usp=sharing)** (first semester of 2026)<br>
        Notes for the class I taught as a teaching assistant for the course. They go from the origins of statistical inference and econometrics (Galton, Frisch, Tinbergen, Haavelmo) to Robert Lucas's macroeconomics: rational expectations, the Lucas Critique, time series, Markov chains, dynamic optimization and real business cycle (RBC) models.

        ### Advanced Topics in Mathematical Economics

        Notes written as a teaching assistant to Professor Carlos Alberto Ramos, UnB, covering the mathematical foundations of the course and applications to economics.

        **[Ordinary Differential Equations](https://drive.google.com/file/d/1GuXtcdxzMkWg2Y2NYz5ox25_vhdeE7P9/view?usp=sharing)** (first semester of 2026)<br>
        Classification of ODEs, separable equations, first-order linear equations (integrating factor method) and the Laplace transform. Applications in economics include the Solow model, public debt dynamics and the adaptive adjustment of expectations.

        **[Linear Algebra: determinants, eigenvalues and eigenvectors](https://drive.google.com/file/d/1SkXprnVFtHUZNVDQkMk3Or7EHwHnsM0u/view?usp=sharing)** (first semester of 2026)<br>
        Geometric interpretation of the determinant, eigenvalues and eigenvectors, the characteristic polynomial, eigenspaces and diagonalization, with worked examples.
    design:
      columns: '1'
  - block: markdown
    id: divulgacao
    content:
      title: Economics outreach
      text: |-
        - [Tudo em todo lugar ao mesmo tempo – Um retrato sobre a dualidade escolha-sacrifício](https://economiamainstream.com.br/artigo/tudo-no-mesmo-lugar-ao-mesmo-tempo-um-retrato-sobre-a-dualidade-escolha-sacrificio/) [Everything everywhere all at once: a portrait of the choice–sacrifice duality], Economia Mainstream
        - [Por que a Democracia importa?](https://substack.com/home/post/p-162367369) [Why does democracy matter?], Econocrítica
        - [Class on the fundamentals of Economics and Microeconomics](https://www.youtube.com/watch?v=-foRzjMJU7k&t=2s) (in Portuguese), [UnB Financial Market League](https://www.lmfunb.com/membros), 2021
    design:
      columns: '1'
  - block: markdown
    id: participacoes
    content:
      title: Appearances
      text: |-
        ### Media interviews

        **[Trabalho, namoro e escola: pessoas autistas contam como lidam com desafios](https://www.correiobraziliense.com.br/cidades-df/2026/01/7307641-trabalho-namoro-e-escola-pessoas-autistas-contam-como-lidam-com-desafios.html)** [Work, dating and school: autistic people describe how they deal with challenges]<br>
        Correio Braziliense, January 18, 2026. Story by Vitória Torres.<br>
        Residents of Brazil's Federal District talk about work, education and relationships on the autism spectrum, alongside a specialist and public officials. In the story, I share my experience as a research assistant at Ipea and argue for workplace inclusion that goes beyond quotas.
    design:
      columns: '1'
  - block: markdown
    id: producoes
    content:
      title: Other works
      text: |-
        ### Artistic work

        #### Trumpet Player

        ##### Orquestra Camaleônica Calango Careta

        ###### EPs and singles {.grupo}

        <p class="obra">Funk Enredo <small>(single, 2025)</small></p>

        Recorded in the second half of 2024 and released on March 3, 2025.<br>
        Composer: Lázaro Lerbach

        <div class="flex flex-wrap gap-3 mb-12">
        {{< button url="https://open.spotify.com/album/5lO18qD8dsBsbJ5Zpaxq2s" text="Spotify" icon="custom/spotify" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://www.deezer.com/album/727098371" text="Deezer" icon="custom/deezer" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://music.youtube.com/watch?v=0ephdvV4-xk" text="YouTube Music" icon="custom/youtubemusic" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Tropidurus cerratensis <small>(EP, 2024)</small></p>

        Recorded in Brasília in the second half of 2023 and released on March 2, 2024.

        1. **O Contrato**<br>Composer: Carlos Eduardo Rodrigues Veloso
        2. **Magrela**<br>Composer: Carlos Eduardo Rodrigues Veloso
        3. **Fissura**<br>Composer: Bruno de Amorim Maciel
        4. **Pizzarolla**<br>Composer: Carlos Eduardo Rodrigues Veloso
        5. **Receita Bem Gostosa (Nham Nham)**<br>Composer: Igor da Costa Arsky
        6. **Samba Pisado**<br>Composers: Carlos Eduardo Rodrigues Veloso and Renê Cosac

        <div class="flex flex-wrap gap-3">
        {{< button url="https://open.spotify.com/album/6NFIrJlmOT81B2TOm2e2Yc" text="Spotify" icon="custom/spotify" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://www.deezer.com/album/551399852" text="Deezer" icon="custom/deezer" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://music.youtube.com/playlist?list=OLAK5uy_m1G9cv0OQQ3_YsBoBLdpo-lzatb6Nh92E" text="YouTube Music" icon="custom/youtubemusic" new_tab="true" style="outline" rounded="full" />}}
        </div>

        ##### Concerts

        ###### Escola de Música de Brasília (EMB) {.grupo}

        <p class="obra">Con Cierto Cubano <small>(Brasília, January 23, 2026)</small></p>

        Big Band of the 47th CIVEBRA, the Brasília International Summer Course.<br>
        Conductor: Joaquín Betancourt Jackman

        **Program**

        1. **A Puerto Padre**<br>Composer: Emiliano Salvador
        2. **Chan Chan**<br>Composer: Compay Segundo (Francisco Repilado)
        3. **O Que Será**<br>Composer: Chico Buarque
        4. **La Danza del Güije**<br>Composer: Joaquín Betancourt Jackman
        5. **Vereda Tropical**<br>Composer: Gonzalo Curiel
        6. **Ao Maestro Joaquín**<br>Composer: Robson Pereira
        7. **Mi Amor Fugaz**<br>Composer: Benny Moré
        8. **Claudia**<br>Composer: Chucho Valdés
        9. **Obsesión**<br>Composer: Pedro Flores
        10. **Guarachi Guaro**<br>Composers: Chano Pozo and Dizzy Gillespie

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=X4sN94wNQI4&t=1167s" text="Watch on YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="conjunto">EMB Big Band</p>

        Trumpet 3 and Trumpet 4.<br>
        Conductor: Adriana Braga

        <p class="obra">Concert of the EMB Big Bands and Super Band <small>(April 14, 2026)</small></p>

        **Program**

        1. **Easy to Love**<br>Composer: Cole Porter<br>Arranger: Sammy Nestico
        2. **All the Things You Are**<br>Composers: Jerome Kern and Oscar Hammerstein II<br>Arranger: Adriana Braga
        3. **Contessa**<br>Composer and arranger: Lennie Niehaus
        4. **Sir Duke**<br>Composer: Stevie Wonder<br>Arranger: Michael Philip Mossman

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=T7wwnV_l-co" text="Watch on YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://drive.google.com/file/d/1XBgnIZ0wzqyHsHDKT7aq6cymCYfAC6aV/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concert of the EMB Big Bands and Super Band <small>(May 19, 2026)</small></p>

        **Program**

        1. **Sir Duke**<br>Composer: Stevie Wonder<br>Arranger: Michael Philip Mossman
        2. **Contessa**<br>Composer and arranger: Lennie Niehaus
        3. **Easy to Love**<br>Composer: Cole Porter<br>Arranger: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley of Boogie Wonderland (Allee Willis and Jon Lind), Let's Groove (Maurice White and Wayne Vaughn) and Sing a Song (Maurice White and Al McKay)<br>Arranger: Paul Murtha

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/15rknl224RSWcC67XCpz0oPlt06TqDA8B/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concert of the EMB Big Bands and Super Band <small>(June 25, 2026)</small></p>

        **Program**

        1. **Earth, Wind and Fire Dance Mix**<br>Medley of Boogie Wonderland (Allee Willis and Jon Lind), Let's Groove (Maurice White and Wayne Vaughn) and Sing a Song (Maurice White and Al McKay)<br>Arranger: Paul Murtha
        2. **All the Things You Are**<br>Composers: Jerome Kern and Oscar Hammerstein II<br>Arranger: Adriana Braga
        3. **A Gentle Touch**<br>Composer and arranger: Paul Clark
        4. **Contessa**<br>Composer and arranger: Lennie Niehaus
        5. **Sir Duke**<br>Composer: Stevie Wonder<br>Arranger: Michael Philip Mossman

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1s_onDnayjBoEgbJLOHYKShmqAhSvv5Zt/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concert of the EMB Big Bands and Super Band <small>(September 22, 2026)</small></p>

        **Program**

        1. **Contessa**<br>Composer and arranger: Lennie Niehaus
        2. **A Gentle Touch**<br>Composer and arranger: Paul Clark
        3. **Sweet Georgia Brown**<br>Composers: Ben Bernie, Maceo Pinkard and Kenneth Casey<br>Arranger: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley of Boogie Wonderland (Allee Willis and Jon Lind), Let's Groove (Maurice White and Wayne Vaughn) and Sing a Song (Maurice White and Al McKay)<br>Arranger: Paul Murtha

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1RSqwe_q8RswlfrlxS-DWCSvYXAiiBh2p/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Concert in Honor of Malu Matos <small>(October 27, 2026)</small></p>

        **Program**

        1. **Earth, Wind and Fire Dance Mix**<br>Medley of Boogie Wonderland (Allee Willis and Jon Lind), Let's Groove (Maurice White and Wayne Vaughn) and Sing a Song (Maurice White and Al McKay)<br>Arranger: Paul Murtha
        2. **Sweet Georgia Brown**<br>Composers: Ben Bernie, Maceo Pinkard and Kenneth Casey<br>Arranger: Sammy Nestico
        3. **Cantaloupe Island** (as soloist)<br>Composer: Herbie Hancock<br>Arranger: Mike Kamuf

        <div class="flex flex-wrap gap-3">
        {{< button url="https://www.youtube.com/watch?v=RxiJz0ETazU&t=5094s" text="Watch on YouTube" icon="custom/youtube" new_tab="true" style="outline" rounded="full" />}}
        {{< button url="https://drive.google.com/file/d/18yyBs3BM8myfc4aqNN94JR8G3Vhwj7Uc/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>

        <p class="obra">Performance by the EMB Big Bands and Super Band <small>(December 1, 2026)</small></p>

        **Program**

        1. **Cantaloupe Island** (as soloist)<br>Composer: Herbie Hancock<br>Arranger: Mike Kamuf
        2. **A Gentle Touch**<br>Composer and arranger: Paul Clark
        3. **Sweet Georgia Brown**<br>Composers: Ben Bernie, Maceo Pinkard and Kenneth Casey<br>Arranger: Sammy Nestico
        4. **Earth, Wind and Fire Dance Mix**<br>Medley of Boogie Wonderland (Allee Willis and Jon Lind), Let's Groove (Maurice White and Wayne Vaughn) and Sing a Song (Maurice White and Al McKay)<br>Arranger: Paul Murtha
        5. **A Big Band Christmas II**<br>Medley of Here Comes Santa Claus (Gene Autry and Oakley Haldeman), Santa Claus Is Coming to Town (J. Fred Coots and Haven Gillespie), Have Yourself a Merry Little Christmas (Hugh Martin and Ralph Blane) and Auld Lang Syne (Scottish traditional)<br>Arranger: Carl Strommen

        <div class="flex flex-wrap gap-3">
        {{< button url="https://drive.google.com/file/d/1AIfNAgp2jwqoMbYSeGmAfNYQLH4hbjRX/view" text="Printed program (PDF)" icon="hero/document-text" new_tab="true" style="outline" rounded="full" />}}
        </div>
    design:
      columns: '1'
---
