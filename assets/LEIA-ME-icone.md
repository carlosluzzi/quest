# Ícone do app (dock do iPad e do Mac)

Registrado em 18/12/2026, depois de um dia inteiro de tentativa e erro.

## Regras

1. **Fundo com um leve degradê, nunca de uma cor só.** O macOS novo (Tahoe) aplica um efeito de
   "vidro" em ícone de fundo chapado com o desenho de outra cor: o desenho fica desbotado e com
   degradê no Dock e no Finder, mesmo com o PNG certo. Conferido no Mac do Carlos com três ícones
   de teste lado a lado: fundo chapado (#F9F9F7 ou #FFFFFF) → desbotado; fundo indo de #FFFFFF
   (topo) a #F1F1EF (pé) → nítido. É esse degradê que o ícone usa hoje.
2. **No Mac o ícone vem do manifest**, não do apple-touch-icon: o Safari grava no app
   (~/Applications/<App>.app/Contents/Info.plist, chave `WKManifestIconKind` = Manifest) e monta o
   ApplicationIcon.icns a partir dos ícones do manifest. Por isso os PNGs do manifest e o do
   apple-touch-icon têm de ser o mesmo desenho, com a mesma margem.
3. **No iPad o ícone vem do apple-touch-icon**: um só link, sem tamanho e sem `?v=`, apontando
   para `/apple-touch-icon.png` na raiz (como no Pilotnote).
4. **Mesmo tamanho do desenho de sempre**: ao refazer, conferir a margem contra o ícone antigo do
   dock, que é o que o Carlos reconhece.
5. **Os PNGs saem do vetor** (`icon.svg`), renderizados direto em cada tamanho
   (`rsvg-convert -w N -h N icon.svg -o icon-N.png`), nunca ampliados de um PNG pequeno.
6. **Ícone novo só aparece reinstalando**: o iPad e o Mac guardam o ícone do dia em que o app foi
   adicionado. Mac: apagar o app da pasta Aplicativos do usuário e usar Safari → Arquivo →
   Adicionar ao Dock. iPad: remover da Tela de Início e adicionar de novo pelo Safari.
7. **Sem ícone "maskable" no manifest.** O Safari do Mac usa o maskable quando existe, e esse tem
   margem extra (zona de segurança do Android): o ícone do Tracker ficou menor no Dock por isso.
   Só ícones "any", com o mesmo desenho do apple-touch-icon.
