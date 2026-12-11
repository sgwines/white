---
layout: default
title: 白酒品鑑指南主頁
---

# 🍾 精選白酒目錄

---

### 🥂 依甜度與風格分類

#### 🔹 微甜 / 酸甜平衡型 (Off-Dry)
{% for wine in site.wines %}
{% if wine.sweetness contains "微甜" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}
{% endif %}
{% endfor %}

---

### 🦪 依搭餐建議分類

#### 適合搭海鮮與生魚片
{% for wine in site.wines %}
{% if wine.food_pairings contains "海鮮" %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }})
{% endif %}
{% endfor %}

---

### 📋 全部酒款總覽
{% for wine in site.wines %}
* [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}（{{ wine.sweetness }}）
{% endfor %}
