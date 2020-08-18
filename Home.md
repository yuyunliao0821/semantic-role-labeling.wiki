# **Semantic role labeling 設計與思考過程**

## 1.一開始採用**rule-based method**:
如：出現在句首的詞標記為Agent, 句尾則為theme/patient等等，句中可能是core verb

但由於語言本身可以做各種變換和無限延伸，每次有不同句子進來就要無限添加新的rules，並不是很有效的做法。

## 2.開始往NER做法思考:

使用NER可以直接將句子中的詞彙標上固定的label, 但同一詞彙出現在句子的不同位置時，語意角色也會不同，因此NER可能無法做到根據語境賦予label的功能。

## 3.以classification的方式來做labelling:

後來想到如果把句子裡詞彙的語意角色全部抓出來當作代表一個句子的label，然後把所有句子當成labelled data丟進classification model訓練呢？
這樣之後的所有句子也可以被歸類到某個category之中

但缺點是這樣無法指定某一個詞彙賦予label，而且只有7000多句的句子當作training data可能不夠，放棄。

## 4.最後就是以word-mapping的形式做最終的做法

以之前人工標記過的詞彙當作基準存放進資料庫，之後如果遇到一樣的詞彙，就直接從資料庫抓出來賦予一樣的label。
這種做法雖然比較基礎簡單，但可以節省運算時間，也不會有model accuracy之類的問題要顧。

