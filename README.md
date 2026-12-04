# Raptor 64

Porte não oficial do **Raptor: Call of the Shadows** (Cygnus Studios / Apogee)
para o Nintendo 64, feito com o [libdragon](https://github.com/DragonMinded/libdragon)
a partir do código-fonte liberado do jogo ([skynettx/raptor](https://github.com/skynettx/raptor)).
Fan game.

> **Este projeto não contém o jogo.** Você precisa dos arquivos `FILE0000.GLB`
> a `FILE0004.GLB` da sua própria cópia (v1.2 ou mais nova, como a da GOG ou Steam).
> A ROM é montada no seu computador.

## Recursos

- Os 3 setores (Bravo Sector, Tango Sector e Outer Regions), jogados até o fim num console real
- Música (OPL3 do jogo gravada na montagem) e todos os efeitos sonoros
- Saves na SRAM do cartucho e cópia no cartão SD do EverDrive
- Menus, loja e cadastro de piloto usáveis com o controle
- Tela convertida pelo RDP, a 23 quadros/s como o original

## O que você precisa

- Windows 10 ou 11 (não precisa instalar nada)
- `FILE0000.GLB` a `FILE0004.GLB` do Raptor v1.2 ou mais nova.
  A versão de 1994 (antes da 1.2) não serve.
- Nintendo 64 com **Expansion Pak** e um flashcart (EverDrive 64, ED64 Plus, SummerCart64...),
  ou o emulador [ares](https://ares-emu.net) com o Expansion Pak ligado

## Como montar a ROM

1. Baixe o `Raptor64-1.0.0.zip` em [Releases](../../releases) e descompacte.
2. Copie os seus `FILE000x.GLB` para a pasta `dados\`.
3. Dê dois cliques em `MONTAR_ROM.bat` e espere o "OK" (2 a 3 minutos).
4. A ROM fica em `saida\raptor64.z64`.

Os controles e os menus estão no `MANUAL.txt` dentro do zip.

## Licença

O código do porte é GPL-2 e vai completo na pasta `codigo-fonte` do zip.
As licenças das ferramentas incluídas (libdragon, Nuked OPL3) estão em
`LICENCAS-TERCEIROS.txt`.

Raptor: Call of the Shadows pertence aos seus donos. Projeto de fã, gratuito,
sem fins comerciais e não afiliado à Cygnus Studios, Apogee / 3D Realms ou Nintendo.
