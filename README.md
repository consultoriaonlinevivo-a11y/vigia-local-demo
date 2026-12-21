# Vigia Local — protótipo demonstrativo

Protótipo estático, em português, com página de apresentação comercial e painel demonstrativo para clientes residenciais e empresariais.

## Abrir

Abra `index.html` em um navegador moderno. Não é necessário instalar dependências nem iniciar um servidor.

## O que já funciona

- Página inicial para apresentar a proposta e os públicos atendidos.
- Acesso à demonstração residencial ou empresarial.
- Alternância de perfil entre residência e empresa, com exemplos diferentes de câmeras e eventos.
- Cena ilustrada de CFTV com pessoas animadas caminhando, quadro de acompanhamento e área de entrada destacada.
- Navegação entre visão geral, câmeras, alertas e configurações.
- Câmeras e eventos simulados para demonstração.
- Criação de um evento fictício pelo botão **Simular evento**.
- Adição de cartões de câmeras fictícias.
- Marcação de alertas como verificados e filtragem por estado.
- Edição de parâmetros demonstrativos, salvos no armazenamento local do navegador.
- Layout adaptável para telas menores.

## Limitações importantes

Este protótipo **não se conecta a câmeras**, DVRs ou NVRs e **não executa inteligência artificial**. As prévias são ilustrações e os eventos são exemplos. RTSP/ONVIF, autenticação real, processamento de vídeo, detecção de permanência/queda, armazenamento seguro e notificações precisam ser implementados e testados separadamente antes de qualquer piloto com imagens reais.

O produto deve apoiar a análise humana. Não deve identificar pessoas nem classificar alguém como suspeito com base em aparência ou vestimenta. Imagens de pessoas exigem controles de acesso, política de retenção e avaliação das obrigações legais aplicáveis.
