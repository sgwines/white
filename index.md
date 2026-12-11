---
layout: default
title: 白酒品鑑指南主頁
---

# 🍾 精選白酒目錄

---

### 🥂 依甜度與風格分類

#### 🔹 微甜 / 酸甜平衡型 (Off-Dry)
{% for wine in site.wines %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}
{% endfor %}

---

### 🦪 依搭餐建議分類

#### 適合搭海鮮與生魚片
{% for wine in site.wines %}
{% if wine.food_pairings %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }})（搭餐：{{ wine.food_pairings | join: "、" }}）
{% endif %}
{% endfor %}
