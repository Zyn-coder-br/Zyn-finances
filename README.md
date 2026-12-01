# Zyn Finance — PWA Local v1.0.0

Aplicativo local para cadastro de pessoas, empréstimos, amortizações de principal e recebimento de juros.

## Estrutura
- `index.html` — estrutura das telas e navegação.
- `styles.css` — identidade visual Royal Purple e layout responsivo.
- `app.js` — regras de negócio, telas e persistência IndexedDB.
- `manifest.webmanifest` — configuração PWA.
- `sw.js` — cache básico para funcionamento offline após o primeiro acesso.

## Como testar
1. Extraia o ZIP.
2. Publique os arquivos em um servidor HTTPS (por exemplo, GitHub Pages) ou rode localmente com um servidor estático.
3. Abra no Chrome/Android e use “Instalar aplicativo” ou “Adicionar à tela inicial”.

> Para instalar como PWA, `file://` não é suficiente. É necessário HTTPS ou `localhost`.

## Regras financeiras
- Pagamento do tipo `principal` reduz o saldo do empréstimo.
- Pagamento do tipo `interest` registra juros recebidos sem reduzir o principal.
- O valor de juros é sempre informado manualmente.
- O saldo é calculado a partir do valor original menos os pagamentos de principal.
- O aplicativo impede registrar amortização acima do saldo restante.

## Dados e segurança
- Dados guardados no IndexedDB do navegador/dispositivo.
- Não há conta, nuvem ou sincronização nesta versão.
- Limpar dados do navegador pode apagar os registros. Use regularmente a exportação de backup JSON.
- Esta versão não é um sistema de contabilidade ou cobrança automatizada; confira os registros e backups.
