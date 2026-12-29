# Porto Vivo — protótipo

Protótipo visual do sistema nervoso dos rios da Amazônia: mapa vivo com embarcações simuladas, nível do rio, previsão de chegada, rastreio de carga e alertas.

## Como testar

Abra `index.html` no navegador (precisa de internet para o mapa Leaflet/OpenStreetMap). Toque nos barcos, mude o controle Cheia ↔ Seca, registre um nível do rio e busque as cargas `PV-1024`, `PV-2048` ou `PV-3072`.

## Limitações honestas

- Todos os dados, barcos, comandantes e previsões são simulados e fictícios.
- Não é navegação real e não substitui capitania, praticagem ou informações oficiais.
- O mapa usa Leaflet e tiles do OpenStreetMap via CDN: sem internet, o mapa não carrega.
- Nada é enviado para servidor; é só visualização da ideia.
