# LEIA PRIMEIRO — BipNota V50.1 Pacote Auditoria Integral
Exportação: 2026-12-24 America/Sao_Paulo. Versão: V50.1-SC (APK versionCode 51, versionName v50.1-SC, com.bipnota.atlas). Commit: NÃO INFORMADO (sem repo git local da V50.1). Nenhuma alteração de código nesta exportação; apenas cópia sanitizada (código do proprietário/segredos redigidos — ver MANIFEST) + documentação/manifesto.

## Estrutura
- codigo-v50.1-sanitizado/ — conteúdo integral do ZIP V50.1 sanitizado: PWA (pwa/app), Android (android/projeto + assets sincronizados), backend PHP (consulta-sefaz.php e testes-php), testes (testes*), APK debug, relatórios/manuais/matrizes.
- documentacao-e-historico/ — ESTADO_ATUAL, HISTORICO, PENDENCIAS, PROXIMA_ACAO, matrizes, relatórios V48–V50.1, changelog, comandos resumo.
- MANIFEST_SHA256.txt — caminho, bytes, SHA-256 de cada arquivo (exceto o próprio manifesto).

## Executar/testar
- PWA: servir codigo-.../v50-1-sc-trabalho/pwa/app/ via HTTPS/localhost (service worker exige contexto seguro); abrir index.html.
- Testes JS: node nos runners em testes-v47/run.js, testes-v49, testes-v50, testes-v501 (ver INSTRUCOES-TESTE.txt e RESULTADOS-TESTES.txt). Java: testes/TesteContratoAtlas.java. PHP: testes-php/teste-parser.php (exige PHP+cURL+SimpleXML; ausência = erro nomeado/BLOCKED).
- Android: build-manual.sh / projeto Gradle em android/projeto; APK debug já incluído. Não substituir assinatura comercial; atualização sobre instalação anterior NÃO PROVADA.
- Backend: consulta-sefaz.php, allowlist HTTPS *.sc.gov.br, redirects revalidados, limite 2MB, DTD/XXE recusado.

## Dependências externas / conhecidos
- QR NFC-e real SC ausente; Samsung/câmera física BLOCKED; consulta oficial real NÃO PROVADA (Cloudflare humano; XML exige certificado contabilista vinculado); PHP real sem binário no ambiente de origem; multiusuário servidor inexistente (local por aparelho); rotação código proprietário servidor pendente; auth release depende backend existente. Proveniência oficial/OCR/consumidor/pendente nunca misturar; pendente fora do saldo. Não burlar CAPTCHA/Cloudflare. Não publicar/produção sem autorização expressa.
