# Introdução

Criado por [Lucianna Santos](http://lattes.cnpq.br/8201328048802169) e apresentado no congresso BSB 2021 e disponível [neste link](https://www.youtube.com/watch?v=Wz3xTJIrQnw).

# Introdução ao Pymol

**Menu de comandos**:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem8.png" width="30%" height="30%"/>
</p>

* **A = Action, S = Show, H = Hide, L = Label, C = Color**

**Comandos básicos**:

* **Para arrastar** – clique com o botão do meio do mouse e arraste.
* **Para alterar o zoom** – clique com o botão direito do mouse e arraste para cima (diminuir zoom) ou para baixo (aumentar zoom).
* **Para girar** – clique com o botão esquerdo do mouse e arraste.
* **Para _cortar_ a exibição de parte da imagem (em níveis de profundidade)** – role o botão do meio do mouse.

Em geral, os comandos podem ser executados a partir do painel de comandos, utilizando os menus descritos acima, ou a partir da linha de comando. Para utilizar a linha de comando, digite o comando e dê enter. Neste tutorial utilizaremos tanto a linha de comando quanto o painel de comandos.

Como carregar uma nova molécula no PyMOL:

* Comando fetch `<PDB>`. Exemplo: fetch 1br6.

**Explicação**: Faz o download de uma estrutura diretamente do site do PDB.

* Comando load `<PDB>`. Exemplo: load 1br6.pdb.

**Explicação**: Carrega uma estrutura de um arquivo local.

* File > Open.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem9.png" width="50%" height="50%"/>
</p>

**Explicação**: Abre uma estrutura PDB navegando as pastas no computador.

# Parte 1 – Explorando opções de representação e preparando uma figura no Pymol

1) Abra o PyMOL pela a linha de comando:

```
pymol &
```

2) Abra a estrutura PDB 7L10, um complexo da protease principal do SARS-CoV-2 (Main protease) com um inibidor otimizado de uma campanha de triagem virtual de 2000 compostos aprovados. Como essa protease é ativa apenas em forma de dí-mero, buscamos sua “biological assembly”, dessa forma utilizaremos a sua forma que se acredita ser funcional (lembrando que todos os comandos devem ser dados dentro do terminal do PyMOL):

```
set assembly, 1
```
```
fetch 7L10
```
3) Inicialmente estarão representados dois monômeros, conforme observado na uni-dade biológica. Ambos monômeros estão na mesma representação. Podemos se-parar, formando dois objetos distintos.
```
split_states 7L10
```
Agora temos os monômeros separados:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem10.png" width="30%" height="30%"/>
</p>

Podemos remover o original:

```
delete 7L10
```
E renomear os outros objetos:
```
set_name 7L10_0001, 7L10_A
```
```
set_name 7L10_0002, 7L10_B
```
Apesar de renomear os objetos ambas as cadeias estão como A, ficando difícil de distinguir as cadeias:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem11.png" width="60%" height="60%"/>
</p>

Podemos alterar a cadeia do objeto 7L10_B para cadeia B:

```
select 7L10_B
```
```
alter (sele), chain="B"
```

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem12.png" width="60%" height="60%"/>
</p>

4) Vamos representar a proteína como cartoon:
```
hide lines
```
```
show cartoon
```

Para distinguir melhor as duas cadeias, altere a cor da cadeia B para ciano:
```
color cyan, chain B
```
OU 
```
util.cbac chain B
```

5) Vamos explorar diferentes representações da estrutura secundária, alterando a forma de representação de hélices e folhas-beta. A cada comando abaixo, observe as modificações:
```
set cartoon_flat_sheets, 0
```
```
set cartoon_smooth_loops, 0
```
```
set cartoon_fancy_helices, 1
```
```
set cartoon_discrete_colors, 1
```
```
set cartoon_highlight_color, 1
```

6) Vamos explorar uma outra exibição da estrutura da proteína na forma de bastões e as águas como esferas, e esconda a representação em cartoon:
```
show sticks
```
```
show nb_spheres
```
```
hide cartoon
```
7) Vamos voltar para a forma de cartoon:
```
hide sticks, chain A or chain B
```
```
hide nb_spheres
```
```
hide wire
```
```
show cartoon
```
8) Crie um objeto contendo apenas o inibidor da cadeia A e um contendo esse mesmo inibidor e as moléculas de água ou resíduos de proteína a no máximo 6 Å de distância do composto.
* para extrair um objeto nomeado **ligante**, contendo a molécula nomeada STC no aquivo PDB:
```
extract ligante, resn XEY and chain A
```
```
show sticks, ligante
```
```
util.cbam ligante
```
* a partir do objeto anteriormente criado (**ligante**), para criar um objeto nomeado **sitio_ligante**, que contenha o objeto anterior e todos os átomos a até 6 Å de distância dos átomos contidos neste objeto:
```
create sitio_ligante, ligante around 6
```
```
hide cartoon, sitio_ligante
```
```
show sticks, sitio_ligante
```
```
util.cbag sitio_ligante
```
```
show nb_spheres, sitio_ligante and resn HOH
```

9) Represente a superfície da proteína com uma transparência, a partir do objeto 7L10_A.

```
show surface, 7L10_A
```
```
color gray, 7L10_A
```
```
set transparency, 0.5
```
10) Mude o fundo para branco e amplie na região do ligante.
```
bg_color white
```
```
zoom sitio_ligante
```

Você deverá obter uma imagem semelhante à figura abaixo (se necessário, utilize o mouse para dar zoom e alterar a orientação até obter uma imagem semelhante à mostrada abaixo):

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem13.png" width="60%" height="60%"/>
</p>

11) Para melhorar a resolução da imagem, defina o tamanho da figura no momento de executar o comando ray:
```
ray
```
12) Salve a imagem com uma resolução específica:
```
png xey_chain_A.png, dpi=300
```
13) Salve a sessão do Pymol (**File** > **Save Session**) como Mpro _parte1.pse
14) Vamos analisar as interações intermoleculares entre inibidor e enzima:

Calcule as interações entre átomos polares do inibidor e a enzima ou moléculas de água.
- Selecione o ligante no menu de seleção

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem15.png" width="30%" height="30%"/>
</p>

No menu **Actions (A)** da seleção, clique em **Find** – **polar contacts** – **to any atoms**
15) Meça a distância entre os átomos envolvidos em cada uma das interações intermoleculares.
- Primeiro esconder a representação da estrutura 7L10_A clicando no nome no menu lateral.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem16.png" width="30%" height="30%"/>
</p>

- No **Menu Wizard**, clique em **Measurement**.
Para medir as distâncias entre dois átomos, clique sucessivamente em cada um:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem17.png" width="50%" height="50%"/>
</p>

Para sair do menu **Measurement**, clicar em **Done**:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem18.png" width="30%" height="30%"/>
</p>

16) Vamos alterar as cores das linhas para visualizarmos melhor. Para isso, digite na linha de comando
```
set dash_color, black
```
17) Após medir todas as distâncias, clique em Done, no Menu Measurement, e salve como Mpro_dist.pse.

# Parte 2 - Re-docking utilizando o Autodock Vina

Vamos inicialmente utilizar a metodologia de reprodução de pose, chamada também de **re-docking**. A metodologia consiste em tentar reproduzir a posição adquirida pelo ligante na estrutura cristalográfica utilizando o programa de atracamento. Portanto, obtemos uma validação do protocolo e um teste do algoritmo de atracamento para o caso da proteína estudada. Ao final, podemos comparar interações e o RMSD entre pose e posição cristalográfica do ligante.
1) Adicione hidrogênios (Estruturas PDB originadas de cristalografia normalmente não possuem hidrogênios).
```
h_add
```
**OBS.**: Para simplificar o tutorial as protonações dos resíduos ASP, CYS, HIS, LYS, e TYR, não foram exploradas. O correto é buscar na literatura a protonação correta para o pH de ativada ou utilizar um programa/servidor de predição com o PROPKA (https://github.com/jensengroup/propka) ou H++ (http://biophysics.cs.vt.edu/).
2) Para o atracamento vamos primeiro remover as moléculas de água (em alguns casos podemos manter algumas moléculas de águas, mas essas moléculas precisam ser analisadas com cuidado):
```
remove resn hoh
```
3) Apesar da estrutura ativa ser o dímero, vamos trabalhar apenas com cadeia A. Vamos salvar arquivos separados para o **receptor** e para o **ligante**. Em **File** > **Export Molecule**

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem19.png" width="30%" height="30%"/>
</p>

Dar o nome de **receptor** para a proteína.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem20.png" width="30%" height="30%"/>
</p>

Faça o mesmo para o **ligante**, salve como **ligante**.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem22.png" width="40%" height="40%"/>
</p>

4) O Vina não faz um pré-cálculo de Grid. Porém, uma demarcação da área de docking (sítio ativo ou até mesmo a proteína toda) precisa ser estabelecida. Como estamos usando uma estrutura que já possui o ligante podemos calcular o centro de massa do ligante para ser o centro da nossa Grid.
```
centerofmass ligante
```

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem23.png" width="40%" height="40%"/>
</p>

Anote esses números. Vamos utilizá-los logo adiante.
5) Podemos fechar o PyMOL não vamos precisar dele para os próximos passos. A preparação para o docking será feita por linha de comando. Já que o programa de docking que vamos utilizar, Vina, foi projetado para não ter uma interface e com isso ser um programa mais leve.

6) Para o docking com o Vina precisamos dos arquivos de entrada no formato PDBQT. Esse formato é uma adaptação do formato PDB. Nele além das coordenadas atômicas temos informação de carga e descrição dos átomos, específico para os programas Vina e Autodock4.
Para criar o PDBQT do receptor basta:

```
pythonsh $mglscripts/prepare_receptor4.p y r receptor.pdb
```

* **pythonsh** é uma versão (antiga) compilada do python para o pacote **MGLTools**. O caminho dele é:
`/programs/mgltools_x86_64Linux2_1.5.6/bin/python`
* **$mglscripts** é um PATH criado para não precisar digitar todo o caminho até o script. O caminho é: `/programs/mgltools_x86_64Linux2_1.5.6/MGLToolsPckgs/AutoDockTools/Utilities24/prepare_receptor4.py`

7) Para criar o PDBQT do ligante basta:

```
pythonsh mglscripts/prepare_ ligand 4.p y l ligante.pdb U ''
```
**OBS.**: -U '' pede para que o script mantenha todos os hidrogênios do ligante. Tirando essa _flag_, apenas os hidrogênios polares permaneceriam.

8) O último arquivo de entrada necessário é o arquivo com os parâmetros do Vina. É um simples arquivo de texto (vamos chamar de config.txt) contendo os seguintes parâmetros:

```
receptor = receptor.pdbqt #Nome do arquivo PDBQT do receptor
ligand = ligante.pdbqt #Nome do arquivo PDBQT do ligante
center_x = 8.417 #Coordenada X do centro da caixa (aqui o centro do ligante)
center_y = -0.06 #Coordenada Y do centro da caixa (aqui o centro do ligante)
center_z = 22.273 #Coordenada Z do centro da caixa (aqui o centro do ligante)
size_x = 25.00 #Tamanho da caixa para o eixo X
size_y = 25.00 #Tamanho da caixa para o eixo Y
size_z = 25.00 #Tamanho da caixa para o eixo Z
out = docked_ligante.pdbqt #Nome do arquivo de saída com as poses do docking
log = docked.log #Arquivo de log com informações da saída do docking
num_modes = 10 #Quantidade de poses
```
**Center_x**, **center_y** e **center_z** são as coordenadas do centro de massa do ligante calculados anteriormente no Pymol. Isso quer dizer que o programa terá sua “região de busca” centrada nessas coordenadas. Para delimitar uma região que compreenda parte da proteína ou um sítio de interesse temos os parâmetros size_x, size_y e size_z, que no nosso caso, estende **25 Å** para cada eixo desse ponto formando uma caixa cúbica nessa região da proteína. A região para docking será então:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem24.png" width="50%" height="50%"/>
</p>

9) Vamos criar o arquivo `config.txt` usando o programa **Vi**:

```
vi config.txt
```

Para entrar em modo de edição temos que apertar a **letra I** no teclado. Vai aparecer `--INSERT--` no canto inferior da tela. Copie (ou digite) as informações anteriores. Para copiar **Ctrl+C** da linha receptor até a linha **num_modes**, para colar clicar com o direito do mouse.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem25.png" width="50%" height="50%"/>
</p>

Para salvar, temos que sair do modo de inserção com **ESC** e depois digitar **:** (**Shift+:**) e **wq**.

10) Agora que temos todos os arquivos necessário, podemos rodar o Vina. Utilizamos o comando:

```
vina config config.txt
```
A seguinte tela vai aparecer:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem26.png" width="50%" height="50%"/>
</p>

**OBS.**: O programa Vina é aleatório e a cada rodada ele escolhe um número aleatório, dado pelo parâmetro chamado seed. Portanto, os resultados podem ser diferentes em cada rodada.

11) Pronto! Já temos os modos calculados pelo **Vina**.
Para verificar os resultados, vamos abrir o arquivo docked_ligante.pdbqt pelo PyMOL, junto com o ligante cristalográfico **ligante.pdb**.
No PyMOL vamos em **File > Open** navegar até a pasta onde estão os arquivos:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem27.png" width="50%" height="50%"/>
</p>

Caso o arquivo PDBQT não aparecer, mude o Tipo para All Files. E selecione os arquivos.
As poses abrem todos juntas na visualização docked_ligante.pdbqt. Para ir passando por elas clique no botão `>` no canto direito inferior.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem28.png" width="50%" height="50%"/>
</p>

12) Olhando todas as **poses**, a que mais se aproximou do ligante cristalográfico foi a primeira (melhor valor de pontuação **-8.7 kcal/mol**). Ou seja, temos aqui um exemplo de sucesso no **re-docking**, onde o programa encontra a pose cristalográfica e ranqueai como sendo o melhor de todos os modos calculados.

13) Para confirmarmos o sucesso do **re-docking**, calculamos o valor de RMSD das primeiras poses. Se o valor do RMSD estiver abaixo de 2.0 Ǻ para a primeira pose, temos um sucesso tanto da função de pontuação quando do algoritmo de busca. Porém, se a primeira pose estiver acima de 2.0 Ǻ, enquanto as poses de colocação próxima possuírem RMSD abaixo, temos uma falha na pontuação.
Voltando ao **TERMINAL**, ou seja, **fora do PyMOL**. Vamos primeiro separar cada uma das poses com o programa **vina_split**:

```
vina_split input docked_ligante.pdbqt
```
Vamos abrir os arquivos **ligante.pdbqt** e o arquivo **docked_ligante_ligand_01.pdbqt** no **PyMOL**. Podemos utilizar o seguinte comando:

```
align docked_ligante_ligand_01, ligante, cycles=0, transform=0
```

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem29.png" width="50%" height="50%"/>
</p>

**OBS.**: A verificação de RMSD só pode ser feita quando temos um ligante cristal para comparar. Em um experimento de docking com ligantes novos esse parâmetro não pode ser calculado. Porém, as interações formadas entre proteína e ligante podem (e devem) ser analisadas e exploradas.

14) Vamos analisar as interações intermoleculares entre essa e a enzima. Abra o ar-quivo do receptor. **Em File > Open** navegar até a pasta onde estão os arquivos. Selecione o arquivo **receptor.pdb**.

Selecione **a pose** no menu de seleção. No menu **Actions (A)** da seleção, clique em: **Find – polar contacts – to any atoms**
Alguma interação foi igual a vista entre ligante do cristal e receptor?
Você pode fazer a mesma coisa para o ligante do cristal e mudar a cor no menu **Color (C)**.

15) Salve (**File > Save Session**) como **Mpro_dock1.pse**. Feche o PyMOL.

# Parte 3 – Cross-docking utilizando o Autodock Vina

Continuando exemplos de atracamento molecular, vamos utilizar a metodologia de **cross-docking**. A metodologia consiste em tentar reproduzir a posição adquirida pelo ligante em uma estrutura cristalográfica diferente. Ou, trocar os ligantes de suas estruturas nativas para verificar se o programa consegue reproduzir a mesma pose em ambientes diferentes. Similar ao **re-docking**, também podemos comparar interações e o RMSD entre pose e posição cristalográfica do ligante.

1) Abra o **PyMOL **e a estrutura **receptor.pdb**.
2) Abra a estrutura **PDB 5R82**, um outro complexo da protease principal do SARS-CoV-2 com um fragmento de ligante:
```
fetch 5R82
```
3) Vamos alinhar as duas estruturas para as coordenadas do novo receptor coincidir com o **receptor.pdb**:
```
align 5R82, receptor
```
4) Como queremos apenas o receptor, vamos remover as águas e os ligantes. E adicionar hidrogênios:
```
remove resn hoh
```
```
remove het
```
```
h_add
```
5) Vamos salvar esse novo receptor em **File > Export Molecule**

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem30.png" width="30%" height="30%"/>
</p>

Dar o nome de **novo_receptor** para a proteína.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem31.png" width="40%" height="40%"/>
</p>

6) Podemos então rodar no terminal (Do **Linux/MacOS**, dentro do container, não no PyMOL) a criação do PDBQT desse PDB:
```
pythonsh $mglscripts/prepare_receptor4.py r novo_receptor.pdb
```
Ao invés de criar um novo arquivo config.txt, vamos copiar o existente com um novo arquivo:
```
cp config.txt novo_c onfig.txt
```

Vamos editar apenas a linha de receptor desse novo arquivo de configuração:
```
vi novo_c onfig.txt
```
<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem32.png" width="70%" height="70%"/>
</p>

Lembrando que para entrar de modo de edição temos que digitar a **tecla I** (`-- INSERT --`). Modificar as linhas:

* **receptor = receptor.pdbqt** para **receptor = novo_receptor.pdbqt**
* **out = docked_ligante.pdbqt** para **out = novo_docked_ligante.pdbqt**
* **log = docked.log** para **log = novo_docked.log**

7) Depois de modificar os arquivos para não sobrescrever os anteriores podemos rodar o Vina:
Sair de modo de edição com ESC e salvar com :wq.

```
vina config novo_ config.txt
```

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem33.png" width="30%" height="30%"/>
</p>

Notemos que o valor de score aumentou da pontuação de **-8.7 kcal/mol** para **-7.7 kcal/mol**. Portanto podemos esperar que a pose ou as interações alcançadas seja diferente do resultado anterior.

8) Vamos voltar para o **PyMOL** e para verificar os resultados. Vamos abrir o arquivo** novo_docked_ligante.pdbqt**, junto com o ligante cristalográfico **ligante.pdb**.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem34.png" width="50%" height="50%"/>
</p>

Olhando todos os resultados podemos ver que nenhuma das poses reproduziu a posição cristalográfica. Apesar, do composto terem docado em uma posição muito próxima, as poses de melhor pontuação estão invertidas.

9) Vamos voltar ao **TERMINAL**, ou seja, fora do **PyMOL** para separar cada uma das poses com o programa **vina_split** e calcular o RMSD:
```
vina_split input novo_docked_ligante.pdbqt
```

Vamos abrir os arquivos **ligante.pdbqt** e o arquivo **novo_docked_ligante_ligand_01.pdbqt** no **PyMOL**. Podemos utilizar o seguinte comando:

```
align novo_docked_ligante_ligand_01, ligante, cycles=0, transform=0
```

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem35.png" width="50%" height="50%"/>
</p>

Podemos ver que o RMSD passa um pouco do corte de 2.0 Å, mostrando que para um novo ambiente o programa não teve muito sucesso em reproduzir a pose original.
Porém, o cross-docking é uma avaliação mais complicada para o programa, pois com o receptor rígido se perde o efeito de encaixe induzido produzido pelo ligante no ambiente nativo.

# Parte 4 – Triagem virtual com Autodock Vina

Para essa parte do Tutorial, vamos fazer uma pequena triagem virtual com poucos compostos para exemplificar de forma rápida o processo. Porém, uma triagem precisa de no mínimo centenas de compostos. Existem muitas maneiras de escolher os compostos para fazer uma triagem. Os compostos podem ser originados do próprio laboratório, de catálogos disponíveis para compra, ou compostos já testados para outros fins. Com isso, a primeira etapa de uma triagem é escolher e preparar todos esses compostos de forma uniforme. Como normalmente são muitos compostos, se faz necessário a utilização de scripts de preparação ou de base de dados especializadas onde a estrutura 3D (ou 2D) do ligante pode ser baixada. Base de dados como ZINC15, PubChem e ChEMBL são muito utilizadas para esse propósito. Nesse exemplo vamos usar o ZINC15.

1) Abra o **ZINC15** (https://zinc15.docking.org/)
Em Catalogs, digitar FDA para buscar apenas compostos aprovados pelo U.S. Food and Drug Administration e clicar em Search:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem36.png" width="50%" height="50%"/>
</p>

Vai aparecer dois catálogos:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem37.png" width="50%" height="50%"/>
</p>

Vamos escolher e clicar no segundo DrugBank FDA Only.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem38.png" width="50%" height="50%"/>
</p>

No canto direito vamos clicar em Browse Substances:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem39.png" width="50%" height="50%"/>
</p>

Vamos escolher 3 substâncias e baixar cada uma delas.

2) Podemos escolher **Aspirin (ZINC53)**, **Baclofen (ZINC61)** e **Dexbrompheniramine (ZINC96)**. Clique em cada uma das páginas e em **Available 3D Representations** clicar no ícone de **Download**:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem40.png" width="50%" height="50%"/>
</p>

Clique em **Mol2**. Os arquivos baixados vão estar no formato **mol2.gz**, ou seja, compactados. Faça o download de todos os compostos escolhidos.
**OBS.:** Talvez seja necessário dar permissão para o navegador baixar esses arquivos.

3) Copie ou mova os arquivos para a pasta de trabalho utilizada nas etapas anteriores. E no terminal vamos descompactar os arquivos:

```
gunzip 166296378.mol2.gz
```
```
gunzip 386595858.mol2.gz
```
```
gunzip 563211153.mol2.gz
```

O arquivo **166296378.mol2** corresponde a **Aspirin (ZINC53)**, **386595858.mol2** é **Baclofen (ZINC61)** e **563211153.mol2** é o **Dexbrompheniramine (ZINC96)**.
Vamos renomear para:

```
mv 166296378.mol2 ligante1.mol2
```
```
mv 386595858.mol2 ligante2.mol2
```
```
mv 563211153.mol2 ligante3.mol2
```

4) Vamos utilizar em nossa triagem o primeiro receptor preparado, o da estrutura **7L10**. Com isso, podemos copiar o arquivo de configuração para o **Vina** anterior e modificar apenas algumas linhas:

```
cp config.txt triagem.txt
```

Vamos retirar as linhas **ligand**, **out** e **log**. E modificar o **num_modes = 10** para **num_modes = 1**. Abra o arquivo com o vi, modifique e salve.


5) Para essa versão do Vina, a triagem é feita composto a composto. Então, vamos criar um script que vai preparar os compostos selecionados (nesse caso apenas) e fazer o docagem com o **Vina**. Criamos um bash script:
```
bash vina_screen_local.sh
```
Esse script vai ler todos os ligantes e depois fazer o docking de cada um, colocando os resultados em uma pasta separada. Podemos digitar ou copiar as seguintes linhas:

```
#! /bin/bash

minhapasta=$(pwd)	#recebe o caminho onde se econtram os arquivos e o script
n=3			#numero de ligantes no arquivo de ligantes
pythonsh='/programs/mgltools_x86_64Linux2_1.5.6/bin/python' #seta o python para rodar os scripts MGLTools
for (( i=1;i<=n;i++ )); do
	echo Preparando ligante $b
	$pythonsh $mglscripts'/'prepare_ligand4.py -l ligante$i.mol2 -U ' ' #prepara cada ligante em pdbqt

done

#Faz o docking de cada um dos ligantes por vez e coloca o resultado em pastas com o nome dos ligantes

for f in ligante*.pdbqt; do
	b=`basename $f .pdbqt`
	echo Processando ligante $b
	mkdir -p $b
	vina --config triagem.txt --ligand $f --out ${b}/out.pdbqt --log ${b}/log.txt
done
```

Depois de salvo, podemos rodar o script com:

```
bash vina_screen_local.sh
```

**OBS.**: O script não está muito refinado (ou perfeito) então acabamos fazendo o docking do ligante.pdbqt junto. Um bom exercício é refazer esse último loop.

6) Pronto. Notemos que todos os compostos novos alcançaram score abaixo do ligante cristalográfico de **~5.5 kcal/mol**. Podemos abrir cada um dos resultados no **PyMOL** junto com a estrutura do receptor (e o ligante cristalográfico para comparação) para ver a como eles foram posicionados e as interações formadas:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem41.png" width="50%" height="50%"/>
</p>

**OBS.**: Como os compostos têm o mesmo nome, eles são inseridos na mesma representação no PyMOL (mais uma coisa a melhorar no script).