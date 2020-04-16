<details>
<summary>Features</summary>
<p>

# Features
## 純文字連結
### 「訂閱鏡週刊」連結
- 連結為以下網址：
  - https://docs.google.com/forms/d/1es1wqWfhwJn2sxDLc-6NRVokGn_fU0_M2YffhKMlcyM/viewform
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer subscribe`
### 「廣告合作」連結
- 連結為以下網址：
  - https://www.mirrormedia.mg/story/ad1018001/index.html?utm_source=mm&utm_medium=footer&utm_campaign=salesteam
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer ad`
### 「活動專區」連結
- 連結為以下網址：
  - https://www.mirrormedia.mg/category/campaign
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer activity`
### 「下載ＡＰＰ」連結
- 連結為以下網址：
  - https://www.mirrormedia.mg/story/20161228corpmkt001/
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer download`
### 「內容授權」連結
- 連結為以下網址：
  - https://www.mirrormedia.mg/story/webauthorize/
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer auth`
## 圖片連結
### LINE
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/line@2x.png)
- 連結為以下網址：
  - https://line.me/R/ti/p/%40cuk1273e
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer line`
### 微博
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/weibo@2x.png)
- 連結為以下網址：
  - http://www.weibo.com/u/6030041924?is_all=1
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer weibo`
### Facebook
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/facebook@2x.png)
- 連結為以下網址：
  - https://www.facebook.com/mirrormediamg/
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer fb`
### Instagram
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/instagram@2x.png)
- 連結為以下網址：
  - https://www.instagram.com/mirror_media/
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer ig`
### RSS Feed
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/feed@2x.png)
- 連結為以下網址：
  - https://www.mirrormedia.mg/rss/rss.xml
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer feed`
### Email
- 圖片樣式：
  - ![](https://www.mirrormedia.mg/assets/mirrormedia/icon/mail@2x.png)
- 連結為以下網址：
  - mailto:mirror885@mirrormedia.mg
- 點擊時需送出以下 GA event：
  - action: `click`
  - category: `footer`
  - label: `footer email`

</p>
</details>

<details>
<summary>Specs</summary>
<p>

# Specs
## 純文字連結
### 「訂閱鏡週刊」連結
- 有一個 `a` tag
  - `href` 應為 `https://docs.google.com/forms/d/1es1wqWfhwJn2sxDLc-6NRVokGn_fU0_M2YffhKMlcyM/viewform`
  - `textContent` 應為 `訂閱鏡週刊`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer subscribe`
### 「廣告合作」連結
- 有一個 `a` tag
  - `href` 應為 `https://www.mirrormedia.mg/story/ad1018001/index.html?utm_source=mm&utm_medium=footer&utm_campaign=salesteam`
  - `textContent` 應為 `廣告合作`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer ad`
### 「活動專區」連結
- 有一個 `a` tag
  - `href` 應為 `https://www.mirrormedia.mg/category/campaign`
  - `textContent` 應為 `活動專區`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer activity`
### 「下載ＡＰＰ」連結
- 有一個 `a` tag
  - `href` 應為 `https://www.mirrormedia.mg/story/20161228corpmkt001/`
  - `textContent` 應為 `下載ＡＰＰ`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer download`
### 「內容授權」連結
- 有一個 `a` tag
  - `href` 應為 `https://www.mirrormedia.mg/story/webauthorize/`
  - `textContent` 應為 `內容授權`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer auth`
## 圖片連結
### LINE
- 有一個 `a` tag
  - `href` 應為 `https://line.me/R/ti/p/%40cuk1273e`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer line`
### 微博
- 有一個 `a` tag
  - `href` 應為 `http://www.weibo.com/u/6030041924?is_all=1`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer weibo`
### Facebook
- 有一個 `a` tag
  - `href` 應為 `https://www.facebook.com/mirrormediamg/`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer fb`
### Instagram
- 有一個 `a` tag
  - `href` 應為 `https://www.instagram.com/mirror_media/`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer ig`
### RSS Feed
- 有一個 `a` tag
  - `href` 應為 `https://www.mirrormedia.mg/rss/rss.xml`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer feed`
### Email
- 有一個 `a` tag
  - `href` 應為 `mailto:mirror885@mirrormedia.mg`
- trigger `click` event 時：
  - 需送出以下 GA event：
    - action: `click`
    - category: `footer`
    - label: `footer email`

</p>
</details>