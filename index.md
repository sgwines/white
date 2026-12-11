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
  - [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}（酸度：{{ wine.acidity }}）
  {% endif %}
{% endfor %}

#### 🔹 極乾 / 清爽型 (Dry)
{% for wine in site.wines %}
  {% if wine.sweetness contains "乾型" or wine.sweetness contains "不甜" %}
  - [**{{ wine.title }}**]({{ wine.url | relative_url }}) — {{ wine.country }} {{ wine.region }}
  {% endif %}
{% endfor %}

---

### 🦪 依搭餐建議分類

#### 適合搭海鮮與生魚片
{% for wine in site.wines %}
  {% if wine.food_pairings contains "海鮮與生魚片" %}
  - [**{{ wine.title }}**]({{ wine.url | relative_url }})
  {% endif %}
{% endfor %}
