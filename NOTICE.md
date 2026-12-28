# Centavento • avisos de distribuição

As modificações da Figueiredo Motion seguem a GNU GPLv3. O texto integral está em LICENSE.
Fontes e dependências mantêm seus próprios avisos e licenças.

Em 14/11/2026 foram modificados a identidade visual, a entrada, o Studio, o tema AMOLED, o importador CSV, o diário em português, o cliente opcional Ollama, os componentes de Windows e Linux, o isolamento de dados e o backup SQLite. A instalação é independente dos serviços e credenciais da distribuição original.

Adaptadores locais mantêm as APIs das versões originais de
flutter_charset_detector_android e system_theme.
As mudanças locais limitam-se ao namespace Android, à retirada do atributo
package no manifesto e ao alinhamento do bytecode Java/Kotlin em bibliotecas
antigas para compatibilidade com AGP 8 e JDKs modernos. Bibliotecas antigas recebem compile SDK 34 para os recursos Android atuais.
Os avisos e as licenças desses pacotes permanecem em suas respectivas pastas.

## Centavento 0.2

Esta versão acrescenta ao tema AMOLED paletas e cores personalizáveis,
melhora a compatibilidade do CSV e integra inferência GGUF nativa no diário.
O código da biblioteca nativa dessa versão incorpora llama.cpp, tag b6500, sob licença MIT.
A cópia da licença acompanha os assets distribuídos na versão 0.2.
Os arquivos GGUF são fornecidos pelo usuário e seguem a licença de cada modelo.

Fonte do motor: https://github.com/ggml-org/llama.cpp/tree/b6500

## Tipografia

Instrument Serif, © 2022 The Instrument Serif Project Authors, é distribuída
sob a SIL Open Font License 1.1. A licença acompanha o aplicativo em
app/assets/fonts/InstrumentSerif-OFL.txt.

Em 21/12/2026 foram introduzidos o tour, o painel, os planos, o Smart Sync,
a restauração, os estilos de ícones e a simulação de compras parceladas.
DM Sans, Inter, Instrument Serif, Inconsolata e Roboto Condensed têm avisos
nos recursos legais da aplicação.

Em 22/12/2026 foram revistos o modelo de acesso, a conta Google, os backups,
o Smart Sync, a tipografia, as transições e a apresentação das licenças.
A distribuição padrão é separada da integração opcional com a loja.

Em 26/12/2026 foram ajustados o cartão e a seleção do gráfico de pizza e
incluídos o serviço de autenticação e validação para Cloudflare Workers,
os testes da versão 1.0 (17) e os avisos da variante Google Play Billing.

Em 27/12/2026 foram atualizados a tela de planos para telas estreitas,
o aviso de teste de licença, o estado das ofertas e a persistência da
desconexão do Drive no Android. O nome de versão continua 1.0 (código 18).

Em 27 e 28/12/2026, a Figueiredo Motion preparou a candidata 1.0 (19).
As alterações abrangem o acesso de revisão, a reconexão da conta do Drive,
a conferência do catálogo antes do pagamento e a separação da validação
de recibos internos e comerciais. A fonte está disponível para inspeção.

## Créditos da obra original

Centavento é um trabalho derivado do Cashew, de James Kokoska e colaboradores.
https://github.com/jameskokoska/Cashew
A base recebida em ZIP corresponde à versão 5.4.3+416, sem identificação
comprovada de commit. Os direitos sobre o código original são preservados.
Este projeto não é uma versão oficial, patrocinada ou aprovada pelo Cashew.
