CSS 是用來設置自己想要的HTML的元素。一個HTML的頁面，可以有許多不同的樣式。(CSS不可以單獨使用)

**CSS的選擇器**

CSS的選擇器有五種 1.簡單選擇器 2.組合器選擇器 3.偽類選擇器 4.偽元素選擇器 5.屬性選擇器

**1.簡單選擇器**

簡單選擇器又分好幾種(這裡簡單介紹其中幾種) ex: 元素選擇器、id 選擇器、類選擇器，等等
  
(1)元素選擇器 : 根據元素名稱選擇 HTML 元素。 在style底下的p{}裡面將文字的位置顏色進行修改


輸入


![image](https://user-images.githubusercontent.com/99935197/173514245-25bef178-2eb8-4bee-8bc5-fffc1b1b524b.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173514489-7b119d74-6a5f-4ec5-80be-7104971273e1.png)


(2)id選擇器 :  id 選擇器使用 HTML 元素的 id 屬性來選擇特定元素。一個元素的 id 在一個頁面中只有一個，所以 id 選擇器用於選擇一個唯一的元素。# 後跟某元素的 id，可以指定特定 id 元素 。id 的名稱不能以數字開頭。

輸入


![image](https://user-images.githubusercontent.com/99935197/173516641-ab3f29df-19e7-497e-8cd8-8ee18bd2d511.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173516706-0ab5c32a-1c4c-4545-bd20-3b4daa2038db.png)


(3)類選擇器 :  用來選擇具有特定類屬性的 HTML 元素。要選擇具有特定類的元素，請輸入句點 (.) 字符，後跟類名。類名不能以數字開頭！


輸入


![image](https://user-images.githubusercontent.com/99935197/173518422-9b08de5e-ad0a-4a06-af0f-0adbfa3a331a.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173518494-6f1bfbc5-5551-4b4a-813a-dcde858652ae.png)

**2.組合器選擇器**

一個 CSS 選擇器可以包含多個簡單的選擇器。在簡單的選擇器之間，我們可以包含一個組合器。組合器是解釋選擇器之間關係的東西。CSS中有四種不同的組合器 : 後代選擇器、
子選擇器、相鄰兄弟選擇器、通用兄弟選擇器。

(1)後代選擇器 : 在is和p的中間空格可以指定<is>元素內的所有<p>元素 (is可改為其他代號)

輸入


![image](https://user-images.githubusercontent.com/99935197/173520069-d9305519-d82c-4cce-81b5-6e43b664b097.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173520168-d55b080c-bfb4-4516-a61f-76ba538367fe.png)

```(2)子選擇器 : 在is和p的中間加入>可以指定<is>元素內的所有<p>元素。

(3)相鄰兄弟選擇器 : 在is和p的中間加入+可以指定<is> 元素內的所有<p>元素用於選擇直接在另一個特定元素之後的元素。

(4)後代選擇器 : 在is和p的中間加入~可以指定<is> 元素內的所有<p>元素作為指定元素的下一個兄弟的所有元素。
```
 **3.偽類選擇器** 

偽類選擇器用來定義元素的特殊狀態。底下簡單介紹幾種偽類選擇器。(偽類是一個冒號)

:hover在 <div> 元素上 把滑鼠放在按鈕上能改變顏色

輸入


![image](https://user-images.githubusercontent.com/99935197/173529705-29a1ae9e-3efc-4f41-9af7-d8661bf078ec.png)

輸出一


![image](https://user-images.githubusercontent.com/99935197/173529980-3afddf34-14c4-4c69-a04c-20bf0a742f0c.png)

輸出二


![image](https://user-images.githubusercontent.com/99935197/173529933-def586dd-e119-4dd8-9825-720b2b0c442f.png)

:first-child 可以改變第一個匹配到p元素的第一個子元素所以數字的1和3會改變

輸入


![image](https://user-images.githubusercontent.com/99935197/173532161-ced9f684-00fb-4b89-8874-8e57a3fed813.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173533459-c97b4885-92a5-4d3b-95cc-953ad7d822d1.png)

:lang 可以在段落內加入字體，類似寫解釋之類的意思。

輸入


![image](https://user-images.githubusercontent.com/99935197/173535384-8b4bebf9-3646-40d6-82fc-75cb3a81e799.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173535438-2ec816ce-9a1c-42ab-889e-0abdc502de71.png)

**4.偽元素選擇器**

偽元素用於設置元素的指定部分的樣式。底下簡單介紹幾種偽元素選擇器。(偽元素類是兩個冒號)

::first-letter偽元素用於為文本的第一個字或字母添加特殊的樣式。(可改變文字顏色、文字背景顏色、字體等等)

輸入


![image](https://user-images.githubusercontent.com/99935197/173526646-5d9942f2-6862-455b-914a-29c492d3b1e7.png)

輸出


![image](https://user-images.githubusercontent.com/99935197/173527041-6b5ee809-fe0d-4fd5-baa8-5759ac9b2047.png)

::first-line偽元素用於為文本的第一行添加特殊樣式。(可改變文字顏色、文字背景顏色、字體等等)

::before偽元素可用於在元素內容之前插入一些內容。(before和after，多了可加入圖片)

::after偽元素可用於在元素內容之後插入一些內容。

**5.屬性選擇器**

可以對具有特定屬性或屬性值的 HTML 元素進行樣式設置。

**CSS的顏色**

與HTML類似無太大差異

**CSS的邊距**

CSS的邊距用於在元素周圍創建空間，在任何定義的邊界之外。

margin可以編輯每一邊的邊距離，在後面接-top可改變頂部、 -right可改變右側、 -bottom可改變底部、 -left可改變可改變左側

輸入

![image](https://user-images.githubusercontent.com/99935197/173542911-dceab06f-6f51-4b64-b2f4-d7bbec275f14.png)

輸出

![image](https://user-images.githubusercontent.com/99935197/173542990-a3a073fc-f033-4192-b2f6-efc357e16428.png)

**CSS的填充**

用來縮短程式碼，在一個屬性中指定所有填充屬性。padding 填充順序是 1. padding-top 2.padding-right 3.padding-bottom 4.padding-left

輸入

![image](https://user-images.githubusercontent.com/99935197/173546808-251a04c0-ed53-477e-9eb3-ce049da0f1bf.png)

輸出

![image](https://user-images.githubusercontent.com/99935197/173546879-e5cd8fad-046d-4988-8005-4bae52057ba5.png)

**CSS的高度和寬度**

利用height和width屬性設置元素的高度和寬度。放入height和width的位置跟padding還有margin一樣

**CSS的盒子模型**

主要是包含了邊距、邊框、填充

輸入


![image](https://user-images.githubusercontent.com/99935197/173549155-bc8719ad-eac6-4281-8e2b-adee827f497d.png)

輸出

![image](https://user-images.githubusercontent.com/99935197/173549233-72703310-6b3a-4c2a-8e3b-e9a8fceeb364.png)


**CSS的列表**

list-style-type屬性可以指定表項標記的類型。

輸入


![image](https://user-images.githubusercontent.com/99935197/173550458-195aa5f4-b2fc-49bf-9f87-a7d4f5b7cc58.png)

輸出

![image](https://user-images.githubusercontent.com/99935197/173550518-170715e1-201b-4d77-b92c-fb392e1870e6.png)

list-style-image屬性可以將圖像指定為表項的標記

list-style-position可以指定列表項標記應出現在內容的內部還是外部


