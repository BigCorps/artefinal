# ArteFinal 2.0 — Medição comercial

- Landing: `www.artefinal.app`
- Ferramenta: `ia.artefinal.app`
- GTM compartilhado: `GTM-MWC4F9RN`
- GA4 compartilhado: `G-VG5BRD5626`

## Fluxo

A landing registra `artefinal_app_click` e `start_free` após consentimento. Links de serviço preservam UTMs e fbclid autorizados entre os hosts; não inclua identificadores de clique em parâmetros de eventos. O novo checkout em minhAi emite `begin_checkout` quando o Pix é emitido e `purchase` somente após confirmação do banco. O valor vem do pedido no servidor, incluindo complementos. `transaction_id` identifica o pedido e `event_id` é compartilhado entre Pixel e CAPI.

A ArteFinal 2.0 tem ferramentas gratuitas e pagamentos avulsos, sem pacotes de créditos no novo checkout. Não ativar campanhas antes da homologação comercial.

## GTM e GA4

1. Conferir Google Tag nos dois hosts e consentimento de cookies.
2. Criar/ajustar eventos GA4 acima, usando value, currency, transaction_id e item_name.
3. Definir purchase como conversão principal; begin_checkout é secundária.
4. Conferir Tag Assistant / DebugView e atribuição entre domínios.
5. Evitar que tags Meta genéricas do GTM disparem outro Purchase quando a integração direta estiver ativa.

## Meta

O backend em minhAi implementa fila de CAPI somente para consentimento explícito e pagamento verificado. Configurar no ambiente da aplicação:
- `NEXT_PUBLIC_ARTEFINAL_META_PIXEL_ID`: conjunto de dados dedicado à ArteFinal.
- `ARTEFINAL_META_CAPI_TOKEN`: segredo de servidor, nunca exposto ao navegador.
- `NEXT_PUBLIC_ARTEFINAL_META_ENABLED`: manter false até homologação.
- `NEXT_PUBLIC_ARTEFINAL_BROWSER_PIXEL_ENABLED`: manter false enquanto não forem revisadas as tags GTM existentes.

Validar no Gerenciador de Eventos Meta com configuração de teste apropriada antes de ativar produção. Não reutilizar o conjunto de dados da ConsultaTec. Nenhuma configuração comercial externa foi alterada por este código.
