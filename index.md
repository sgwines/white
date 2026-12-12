---
layout: default
title: 白酒品鑑指南主頁
---

# 🍾 精選白酒目錄

### ✨ 精選酒款頁
* [**Fritz Haag Riesling QbA 2023**]({{ "/fritz-haag-riesling-qba-2023.html" | relative_url }}) — 德國 Mosel 微甜麗絲玲

---

### 🥂 依甜度與風格分類

#### 🔹 微甜 / 酸甜平衡型 (Off-Dry)
{% assign all_wines = site.wines | default: site.pages %}
{% for wine in all_wines %}
{% if wine.sweetness contains "微甜" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}
{% endif %}
{% endfor %}
#### 🔹 極乾 / 清爽型 (Dry)
{% for wine in site.wines %}
{% if wine.sweetness contains "乾型" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}
{% endif %}
{% endfor %}
---

### 🦪 依搭餐建議分類

#### 適合搭海鮮與生魚片
{% for wine in site.wines %}
{% assign food_str = wine.food_pairings | join: " " %}
{% if food_str contains "海鮮" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }})
{% endif %}
{% endfor %}

---

### 📋 全部酒款總覽
{% assign all_wines = site.wines | default: site.pages %}
{% for wine in all_wines %}
{% if wine.title != "白酒品鑑指南主頁" and wine.title != "404" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}（{{ wine.sweetness }}）
{% endif %}
{% endfor %}
