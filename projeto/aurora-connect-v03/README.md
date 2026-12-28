# Aurora Connect V03 — Navegação digital (protótipo funcional)

Esta versão é desenvolvida em branch separada, sem alterar a aplicação V02 nem publicar na Vercel.

## Abrir localmente
Sirva esta pasta por HTTPS ou localhost (por exemplo, com um servidor estático). A geolocalização e o service worker exigem contexto seguro. Abra `index.html`.

## O que já está implementado nesta etapa
- Interface digital responsiva, com mapa Leaflet e camadas de ruas/satélite.
- Busca de locais via OpenStreetMap Nominatim.
- Cálculo de rota de carro via OSRM, com geometria e etapas de manobra.
- Obtenção de localização e acompanhamento contínuo por GPS durante a navegação.
- Distância, duração estimada, horário previsto, velocidade medida pelo GPS e instruções faladas.
- Salvamento local da geometria da rota e das instruções para recuperação sem internet.
- PWA inicial (manifesto, ícone SVG e service worker).
- Cache oportunista de arquivos do aplicativo e de blocos de mapa que já tenham sido carregados.

## Limites importantes — não anunciar como navegação offline completa
- A rota e as instruções podem ser recuperadas offline, mas a visualização cartográfica depende de blocos de mapa já armazenados no cache.
- O aplicativo ainda não baixa previamente uma região inteira de mapas; não faz pré-carregamento em massa de tiles do OpenStreetMap.
- O mecanismo de rotas OSRM é online. Não há recálculo offline nem desvio alternativo offline nesta etapa.
- Se o usuário sair da rota sem conexão, o aplicativo informa a limitação; não inventa uma alternativa.
- GPS e voz dependem de permissões, bateria, hardware e suporte do navegador.
- O cálculo online depende da disponibilidade e das políticas dos serviços públicos Nominatim e OSRM. Para produção, avaliar instâncias próprias ou provedores contratados e limites de uso.
- Não há tráfego ao vivo, radares integrados, feed de câmeras, detecção de veículos ou alertas operacionais de risco.

## Próximas etapas técnicas
1. Testar em iPhone/Safari e Android/Chrome, incluindo instalação PWA e permissões de GPS.
2. Adicionar seleção explícita entre resultados de geocodificação (em vez de confirmação do primeiro resultado).
3. Escolher provedor/licença de mapas que permita pré-carregamento regional legal e tecnicamente sustentável.
4. Empacotar dados regionais de roteamento (Valhalla ou solução equivalente) para navegação e recálculo offline.
5. Implementar progresso de rota com correspondência ao traçado (map matching) e testes de precisão.
6. Só depois integrar dados oficiais da SEINFRA/SIT, CONDER e fontes autorizadas de câmeras.

## Privacidade
A posição é solicitada ao navegador e usada no dispositivo para a experiência de navegação. Esta etapa não envia histórico de localização para um backend Aurora.
