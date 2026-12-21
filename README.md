# Vigia Local — protótipo demonstrativo

Protótipo estático, em português, com página de apresentação comercial e painel demonstrativo para clientes residenciais e empresariais.

## Abrir

Abra `index.html` em um navegador moderno. Não é necessário instalar dependências nem iniciar um servidor.

## O que já funciona

- Página inicial para apresentar a proposta e os públicos atendidos.
- Acesso à demonstração residencial ou empresarial.
- Alternância de perfil entre residência e empresa, com exemplos diferentes de câmeras e eventos.
- Cena ilustrada de CFTV com pessoas animadas caminhando, quadro de acompanhamento e área de entrada destacada.
- Adição de arquivo de vídeo local MP4, WebM ou MOV para reprodução manual de gravações de teste no navegador.
- Navegação entre visão geral, câmeras, alertas e configurações.
- Câmeras e eventos simulados para demonstração.
- Criação de um evento fictício pelo botão **Simular evento**.
- Adição de cartões de câmeras fictícias.
- Marcação de alertas como verificados e filtragem por estado.
- Edição de parâmetros demonstrativos, salvos no armazenamento local do navegador.
- Layout adaptável para telas menores.

## Testar uma gravação

1. Abra a demonstração e entre no painel residencial ou empresarial.
2. Acesse **Câmeras** e escolha **Adicionar câmera**.
3. Informe um nome/local e selecione o MP4, WebM ou MOV no campo **Vídeo real para testar**.
4. Clique em **Adicionar** e use os controles do vídeo para reproduzir a gravação.

A gravação é reproduzida localmente nesta aba do navegador; o protótipo não a envia à internet e não a mantém depois de fechar ou recarregar a página. Para privacidade, não coloque gravações reais no repositório público.

## Limitações importantes

Este protótipo **não se conecta a câmeras**, DVRs ou NVRs e **não executa inteligência artificial**. As cenas e os eventos automáticos são exemplos. Um vídeo escolhido no formulário de câmeras é reproduzido localmente no navegador e não é enviado a um servidor; ele não é guardado após recarregar ou fechar a página. RTSP/ONVIF, autenticação real, análise de vídeo, detecção de permanência/queda, armazenamento seguro e notificações precisam ser implementados e testados separadamente antes de qualquer piloto com câmeras reais.

O produto deve apoiar a análise humana. Não deve identificar pessoas nem classificar alguém como suspeito com base em aparência ou vestimenta. Imagens de pessoas exigem controles de acesso, política de retenção e avaliação das obrigações legais aplicáveis.
