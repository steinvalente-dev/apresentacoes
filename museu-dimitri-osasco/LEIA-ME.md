# museu-dimitri-osasco — como remontar

Peça do **Museu Dimitri Sensaud de Lavaud (Osasco)**, frente Estúdio Sarasá. 1º tiro, R00, 07/12/2026.

```
python3 sistemas/montar.py museu-dimitri-osasco --marca sarasa \
        --deck museu-dimitri-osasco/deck.json \
        --img  museu-dimitri-osasco/fonte --sobrescrever
node    sistemas/validar.mjs museu-dimitri-osasco/apresentacao.html
```

- Abre com o pacote `sarasa-sobre` (índices 0–2 do `deck`).
- Imagens em `fonte/`: extraídas do Projeto Executivo de Restauração (Sarasá, ago/2026), em baixa
  resolução. Trocar pelos originais do registro fotográfico da equipe quando chegarem.
- Slide "mapeamento de danos": quatro slots vazios (`src:""`) até a equipe confirmar as pranchas.
- `earth-3d` centrado na Coordenada do Notion (−23,5296382 / −46,7880081). Peça de link.
