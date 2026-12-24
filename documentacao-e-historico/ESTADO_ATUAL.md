# ESTADO_ATUAL.md — BIPNOTA / ATLAS

**Última atualização:** 23/12/2026  
**Projeto ativo:** BipNota  
**Fase ativa:** Fase 1 — MVP funcional e validação pré-venda  
**Estado geral:** **NÃO APROVADO PARA VENDA / NÃO PROVADO NO SAMSUNG**  
**Publicação em produção:** NÃO AUTORIZADA NESTA ETAPA DE TESTE  

## 1. Objetivo da Fase 1

Entregar um MVP estável, seguro, instalável e comprovado, com o núcleo anunciado funcionando. A venda somente poderá começar depois da aprovação dos critérios essenciais do MVP. A versão completa, com as funcionalidades adicionais, será tratada na Fase 2.

## 2. Estado técnico conhecido

| Item | Estado | Base da informação |
|---|---|---|
| Projeto original / PWA v43 | Existe; backup declarado pelo MUSE | Relatório de execução ATLAS Local de 23/12/2026 |
| PWA consolidada v44-atlas-local | Preparada localmente; não publicada | Relatório do MUSE |
| Correções de pendências, saldo e mesclagem de itens | Declaradas como corrigidas localmente; não comprovadas no aparelho | Relatório do MUSE |
| Salvamento antes da câmera | PARCIAL | Relatório do MUSE |
| jsQR local | Declarado incluído; arquivo e hash ainda precisam ser conferidos no pacote | Relatório do MUSE |
| OCR/Tesseract offline | NÃO PROVADO; dependência CDN permanece | Relatório do MUSE |
| Classificação de documento gerencial | PARCIAL; falso negativo conhecido | Relatório do MUSE |
| Consulta automática SEFAZ/SC | NÃO PROVADA; Cloudflare bloqueou consulta de servidor | Relatórios e especificação do projeto |
| Android WebView | Código-fonte declarado; APK agora declarado disponível pelo MUSE, mas binário não foi anexado nesta conversa | Mensagem do MUSE; falta conferência independente |
| APK v44-atlas-local debug | MUSE informou `com.bipnota.atlas` e SHA-256 `bf355ee9153288cbd68a8d7488b8cff0be62f808c45e71d5a0e24a97f85e8b32`; **não conferido sem o arquivo** | Mensagem do MUSE |
| Assinatura APK | MUSE declarou `apksigner OK`; **não verificada independentemente** | Mensagem do MUSE |
| Instalação paralela | Declarada pelo MUSE; ainda precisa ser verificada no APK e no Samsung | Mensagem do MUSE |
| Página `bipnota.com/app` e fluxo Android/iPhone | Requisito definido; implementação e operação ainda NÃO DEMONSTRADAS | Requisito do usuário e relatórios recebidos |
| Logomarca clicável para entrar | Requisito definido; funcionamento ainda NÃO DEMONSTRADO | Requisito do usuário |
| Regressão completa do MVP | PARCIAL / NÃO EXECUTADA integralmente | Relatório do MUSE |
| Teste real no Samsung | NÃO EXECUTADO | Relatório do MUSE |
| Publicação | NÃO PUBLICADO | Relatório do MUSE |

## 3. Regras e decisões já autorizadas

1. O MUSE está autorizado a trabalhar na cópia isolada, corrigir o código, instalar ferramentas gratuitas necessárias, compilar o Android e executar testes técnicos.
2. O MUSE está autorizado a preparar a publicação controlada depois de todos os gates técnicos; isso **não** autoriza publicar enquanto os critérios de aceitação não forem aprovados.
3. Não apagar dados, não limpar armazenamento e não desinstalar o aplicativo atualmente usado antes de backup e plano comprovado de preservação.
4. Não burlar CAPTCHA, não automatizar validações humanas e não usar sessões/cookies indevidamente.
5. Não alterar preço, checkout, webhook ou páginas comerciais fora do escopo autorizado.
6. Não misturar o BipNota com Ponte33, Brevo, Kickante ou qualquer outro projeto.
7. Não declarar corrigido, compilado, testado, publicado ou operacional sem evidência verificável.

## 4. Escopo de aprovação do MVP — Fase 1

A aprovação comercial deve cobrir, no mínimo:

- Acesso à página `bipnota.com/app` e fluxo de instalação Android/iPhone correspondente à arquitetura realmente entregue.
- Logomarca oficial acima dos botões de instalação; logomarca clicável para entrar; botão verde “Entrar no BipNota” também funcional.
- Cadastro/entrada e identificação visível da versão.
- Fotografia somente do QR Code, leitura e validação da chave fiscal.
- Registro persistente e pendente visível antes de processamento demorado.
- Tratamento claro de falha, cancelamento ou ausência de internet, sem perder o registro.
- Consulta fiscal permitida e recuperação comprovada de estabelecimento, data, itens e total; validações humanas devem ser realizadas pelo usuário, sem automação ou burla.
- Conferência entre itens e total; somente compras confirmadas entram no saldo.
- Histórico básico, categorias e relatórios básicos que tenham sido definidos como parte do MVP.
- Persistência depois de fechar e reabrir, sem perda de dados.
- Atualização/cache com versão identificável e sem apagar dados.
- Regressão das funções anunciadas no MVP.

Não anunciar como pronta nenhuma função cuja operação não tenha sido comprovada. Funcionalidades expressamente classificadas como pós-MVP permanecem na Fase 2.

## 5. Critério de verdade

- **DECLARADO:** consta em mensagem ou relatório, mas não foi conferido independentemente.
- **INSPECIONADO:** arquivo/código/artefato foi efetivamente aberto e examinado.
- **TESTADO:** teste foi executado e existe resultado/evidência identificável.
- **APROVADO NO DISPOSITIVO:** fluxo foi executado no aparelho real e os resultados foram conferidos.

Não converter DECLARADO ou TESTADO EM SIMULAÇÃO em APROVADO NO DISPOSITIVO.

## 6. Último ponto de parada

O MUSE informou versão `v44-atlas-local / Fase 1 debug`, pacote `com.bipnota.atlas`, assinatura debug verificada e hash SHA-256 `bf355ee9153288cbd68a8d7488b8cff0be62f808c45e71d5a0e24a97f85e8b32`. Também informou que o aplicativo instala em paralelo e não altera os dados da instalação atual.

**Todos esses pontos permanecem DECLARADOS até que o APK binário e os comprovantes sejam entregues e verificados.** O APK não foi disponibilizado como arquivo nesta conversa.

## 7. Próxima ação única

Consultar `PROXIMA_ACAO.md`. Não reiniciar a auditoria, não criar outra versão e não repetir solicitações de autorização já concedidas. Executar somente a próxima ação definida nesse arquivo.

## Atualização auditoria 23/12/2026 — v46-atlas-seguro-local
Hashes GitHub conferidos pelo auditor. Bloqueios 1-2 corrigidos localmente: código proprietário removido do cliente (comprometido; rotação servidor NÃO EXECUTADA), escrita produção bloqueada no debug. Novo APK limpo v46, versionCode 3, SHA-256 199660a3bbdaf27394dba78a88f5c89274c3e1a2f5c2a9f65a4aab85a93beb1d. NÃO PUBLICADO, MVP NÃO APROVADO, Samsung/SEFAZ NÃO PROVADO.
