<div align="center">

# REVITCAD

**Programa de autoria BIM de código aberto, em Rust, derivado do ConstructCraft.**

</div>

<div align="justify">

## 1 O QUE É

O REVITCAD é uma cópia (*fork*) do [ConstructCraft](https://github.com/francisreboucas/constructcraft), programa livre e de código aberto de Modelagem da Informação da Construção (BIM), escrito em Rust com egui e wgpu e independente de qualquer fornecedor comercial. Destina-se a arquitetos e engenheiros que modelam edificações e precisam de plantas, cortes, elevações, vistas 3D, tabelas e pranchas coordenadas.

Um único modelo paramétrico é a fonte da verdade: plantas de piso e de forro, cortes, elevações, vistas 3D, legendas, tabelas e pranchas são consultas sobre esse modelo e se atualizam automaticamente a cada alteração. A interface segue as convenções comuns aos programas de CAD e BIM (barra de acesso rápido, faixa de opções, paleta de propriedades, navegador de projeto e atalhos de duas letras), sem copiar ícones, artes ou textos de nenhum produto.

## 2 O QUE FAZ

- **Modelagem em planta**: paredes encadeadas com junções em L e em T, portas e janelas hospedadas com abertura automática, pisos, forros e telhados (plano, uma água, duas águas e quatro águas) por esboço ou a partir das paredes, ambientes com área e perímetro, eixos e cotas.
- **Estrutura e circulação**: pilares, vigas, fundações (sapatas isoladas e corridas, radier), lajes, armaduras com tabela de aço, contraventamentos, treliças, escadas e guarda-corpos, além de modelo analítico.
- **Instalações (MEP)**: tubulações e eletrodutos em rede com conexões derivadas, dimensionamento de esgoto, de água e de circuitos, quadros com diagrama unifilar e quadro de cargas, plantas de hidráulica e de elétrica com identificação.
- **Componentes paramétricos**: mobiliário, louças e marcenaria definidos por expressões sobre parâmetros, com editor próprio, biblioteca inicial e arquivos `.ccomp`.
- **Vistas, tabelas e pranchas**: elevações e cortes com remoção de linhas ocultas e hachuras, tabelas de todas as categorias com exportação em CSV e pranchas A0 a A4 exportadas em PDF e SVG vetoriais.
- **Gráficos de vista e fases**: visibilidade e sobreposições por categoria e elemento, filtros por regra, modelos de vista, ocultação temporária e fases de obra (existente, demolido, novo).
- **Importação e exportação**: exportação IFC4 e importação IFC2X3 e IFC4, importação de SketchUp, OBJ e glTF, DWG e DXF como base de desenho, imagens e SVG como fundo, e exportação DXF.
- **Automação**: todas as operações são comandos com parâmetros JSON, executáveis pela linha de comando `ccad`, por scripts e plugins em Lua 5.4, por macros gravadas na interface e por agentes de IA através de servidor MCP.
- **Idiomas e unidades**: interface em doze idiomas, incluindo português do Brasil, e unidades métricas ou imperiais.

## 3 TELAS

<p align="center"><b>Figura 1 – Tela inicial</b></p>
<p align="center"><img src="crates/cc_app/tests/snapshots/home_light.png" width="900" alt="Tela inicial"></p>
<p align="center"><sub>Fonte: imagem do repositório REVITCAD (2026).</sub></p>

## 4 COMO INSTALAR

Este repositório ainda não publica releases com instalador. O programa é compilado a partir do código-fonte (seção 7); o SIGERALL abre a versão compilada instalada em `%LOCALAPPDATA%\Programs\REVITCAD` pelo cartão "REVITCAD" (aba APPS).

Os instaladores do projeto original (MSI para Windows, `.deb` e AppImage para Linux e `.dmg` para macOS) estão na página de [releases do ConstructCraft](https://github.com/francisreboucas/constructcraft/releases). As compilações não são assinadas digitalmente; no Windows, o SmartScreen pode alertar sobre editor desconhecido.

## 5 COMO USAR

1. Abra o programa e crie um projeto novo ou abra um arquivo `.ccad` (por exemplo, `examples/casa_simples.ccad`).
2. Defina níveis, unidades e materiais em Gerenciar.
3. Modele paredes, portas, janelas, pisos e telhados pelas ferramentas da faixa de opções ou pelos atalhos (WA, DR, WN, SB, TE).
4. Acrescente estrutura, instalações, ambientes, eixos e cotas.
5. Organize vistas, tabelas e pranchas pelo navegador de projeto.
6. Exporte pranchas em PDF ou SVG, tabelas em CSV e o modelo em IFC.

A paleta de comandos (Ctrl+Shift+P) localiza qualquer comando ou vista pelo nome, e a dica de cada botão mostra o atalho, a função e o motivo de estar indisponível.

## 6 DADOS E SEGURANÇA

Os projetos ficam em arquivos `.ccad` (texto RON versionado e legível) gravados de forma atômica na pasta escolhida pelo usuário; a cópia de segurança consiste em guardar esses arquivos. Na inicialização, no máximo uma vez por dia, o programa consulta a API do GitHub para saber se há versão mais nova e apenas exibe um aviso, sem baixar nada; a consulta pode ser desligada em Arquivo → Sobre ou com a variável de ambiente `CONSTRUCTCAD_NO_UPDATE_CHECK=1`.

## 7 DESENVOLVIMENTO

Requer o conjunto de ferramentas estável recente do Rust (edição 2024).

```sh
cargo run --release -p cc_app                                    # projeto novo
cargo run --release -p cc_app -- examples/casa_simples.ccad      # abrir um projeto
cargo run --release -p cc_app -- examples/casa_simples.ccad --view "Elevação: Sul"
cargo run --release -p cc_app -- --lang en                       # interface em inglês
cargo run -p cc_core --example casa_simples                      # regenerar o exemplo
```

Testes e verificações:

```sh
cargo nextest run --workspace   # instalar uma vez: cargo install cargo-nextest --locked
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
CC_UI_SNAPSHOTS=1 cargo nextest run -p cc_app snapshots    # capturas da interface (ver docs/interface.md)
```

Validação das exportações IFC com o IfcOpenShell (usado apenas em testes):

```sh
pip install -r scripts/requirements-ifc.txt
cargo run -p cc_ifc --example export_ifc -- examples/casa_simples.ccad casa_simples.ifc
python scripts/validate_ifc.py casa_simples.ifc
```

Automação pela linha de comando e por MCP:

```sh
ccad commands                                   # lista os comandos
ccad schema wall_create                         # parâmetros de um comando
ccad -p house.ccad --save run wall_create start=[0,0] end=[5,0] height=2.8
ccad -p model.ifc --save-as model.ccad run project_info     # importa um arquivo IFC
ccad -p house.ccad script build.jsonl           # um {"command": ..., "args": {...}} por linha
```

No Claude Code, o servidor MCP é registrado com `claude mcp add constructcad -- ccad mcp`.

Arquitetura (`crates/`): `cc_core` (modelo BIM, transações de desfazer e refazer, persistência `.ccad`), `cc_geom` (geometria derivada), `cc_views` (desenhos 2D, tabelas, pranchas e exportação PDF/SVG), `cc_render` (renderizador 3D wgpu), `cc_ifc` (exportação e importação IFC), `cc_skp` (leitura e escrita SketchUp), `cc_engine` (operações como comandos com JSON Schema), `cc_plugins` (scripts e plugins Lua), `cc_cli` (`ccad` e servidor MCP) e `cc_app` (aplicação eframe/egui). As traduções ficam em `assets/i18n/*.ftl`.

Documentação: [README em português](README.pt-BR.md), [guia da interface](docs/interface.md), [guia de automação](docs/automation.md), [referência de comandos](docs/commands.md), [histórico de mudanças](CHANGELOG.md), [como contribuir](CONTRIBUTING.md), [código de conduta](CODE_OF_CONDUCT.md) e [segurança](SECURITY.md). A biblioteca gratuita de componentes `.ccomp` está em [ConstructCraft Components](https://github.com/francisreboucas/constructcraft-components).

Créditos e licença: baseado no [ConstructCraft](https://github.com/francisreboucas/constructcraft), Copyright © Francis Rebouças, licenciado sob a [GNU General Public License v3.0 ou posterior](LICENSE) (GPL-3.0-or-later); este *fork* mantém a mesma licença. O ícone original do aplicativo é de Magnific – Flaticon (ver `assets/icons/FLATICON.txt`). A fonte Inter é © The Inter Project Authors, sob a [SIL Open Font License 1.1](assets/fonts/OFL-Inter.txt). O *crate* `cc_skp` deriva do OpenSKP e mantém sua [licença MIT](crates/cc_skp/LICENSE).

Independência: o projeto não é afiliado, patrocinado nem endossado pela Autodesk e não lê arquivos `.rvt`; modelos do Revit entram por exportação IFC. Autodesk e Revit são marcas registradas da Autodesk, Inc.

</div>

---

<div align="center"><sub>Família SIGER — abre e atualiza pelo SIGERALL.</sub></div>
