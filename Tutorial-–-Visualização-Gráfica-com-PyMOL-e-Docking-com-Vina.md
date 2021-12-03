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
* para extrair um objeto nomeado ligante, contendo a molécula nomeada STC no aquivo PDB:
```
extract ligante, resn XEY and chain A
```
```
show sticks, ligante
```
```
util.cbam ligante
```
* a partir do objeto anteriormente criado (ligante), para criar um objeto nomeado sitio_ligante, que contenha o objeto anterior e todos os átomos a até 6 Å de distância dos átomos contidos neste objeto:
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
13) Salve a sessão do Pymol (File > Save Session) como Mpro _parte1.pse
14) Vamos analisar as interações intermoleculares entre inibidor e enzima:

Calcule as interações entre átomos polares do inibidor e a enzima ou moléculas de água.
- Selecione o ligante no menu de seleção

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem15.png" width="30%" height="30%"/>
</p>

No menu Actions (A) da seleção, clique em Find – polar contacts – to any atoms
15) Meça a distância entre os átomos envolvidos em cada uma das interações intermoleculares.
- Primeiro esconder a representação da estrutura 7L10_A clicando no nome no menu lateral.

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem16.png" width="30%" height="30%"/>
</p>

- No Menu Wizard, clique em Measurement.
Para medir as distâncias entre dois átomos, clique sucessivamente em cada um:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem17.png" width="50%" height="50%"/>
</p>

Para sair do menu Measurement, clicar em Done:

<p align="center">
  <img src="https://github.com/bm-silva/tutorial_docking_vina/blob/main/imagens/imagem18.png" width="30%" height="30%"/>
</p>

16) Vamos alterar as cores das linhas para visualizarmos melhor. Para isso, digite na linha de comando
```
set dash_color, black
```
17) Após medir todas as distâncias, clique em Done, no Menu Measurement, e salve como Mpro_dist.pse.