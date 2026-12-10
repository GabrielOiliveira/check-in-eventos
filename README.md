# Check-in de Eventos

![Leitura do QR Code](tela-leitura.png)
![Lista de convidados](tela-lista.png)

App de celular para controlar a entrada em eventos. Na portaria, lê o QR Code do convite, mostra se ele é válido e registra a entrada. Eu fiz o app e a geração dos QR Codes para um evento particular.

Esta é uma versão de demonstração, com nomes inventados.

**Para testar:** abra a página e use a senha `demo-2026`. Os códigos dos convites de exemplo são `DEMO0001` a `DEMO0011`.

## O que ele faz

- Lê o QR Code pela câmera do celular
- Busca o convidado pelo nome, quando ele esquece o convite
- Avisa se o convite já foi usado
- Destaca crianças e menores de idade para a portaria
- Funciona sem internet e guarda as entradas no aparelho
- Exporta as entradas para CSV (abre no Excel)
- Instala na tela inicial como app (PWA)

## Como foi feito

HTML, CSS e JavaScript puro, sem framework. Service worker para funcionar offline e leitura de QR com a biblioteca jsQR. A lista de convidados fica criptografada (AES-GCM) e só abre com a senha da portaria. No evento real, as portarias sincronizavam por uma planilha do Google; nesta demo a sincronização está desligada.
