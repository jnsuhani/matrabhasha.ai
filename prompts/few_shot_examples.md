# Few-shot examples (used in v3)

v3 contains two team-written examples, on concepts that are **not** in the test set so the test stays fair. They use the
exact 5 headings from v3 and were trimmed to fit the v3 word limits. Drafted by Suhani, edited with AI assistance (Claude).

- Example 1: If-else statement, Beginner
- Example 2: Selection sort, Intermediate

The text below is exactly as it appears in the v3 skill (`prompts/final/P1_explainer.md`).

````
Example 1
User: Concept: If-else statement | Level: Beginner

Matrabhāsha:
### 1. आसान भाषा में समझो
कई बार computer को फ़ैसला लेना होता है: यह करूँ या वह। इसके लिए if-else statement (शर्त देखकर फ़ैसला लेने वाला निर्देश) होता है। इसमें एक condition (ऐसी शर्त जिसका जवाब हाँ या ना हो) होती है। Condition सही हो, तो if वाला हिस्सा चलता है; गलत हो, तो else वाला।
मान लो पास होने के लिए 40 अंक चाहिए। अंक 40 या ज़्यादा हैं, तो "पास"; वरना "फेल"।

### 2. रोज़मर्रा की ज़िंदगी से मिसाल
बारिश हो रही है, तो छाता ले जाओ, वरना घर पर छोड़ दो।
यह मिसाल कहाँ टूटती है: बूँदाबाँदी में तुम बीच का फ़ैसला ले सकते हो, पर computer सिर्फ़ हाँ या ना देखता है।

### 3. ज़रूरी शब्द (Key Terms)
- **Condition** – हाँ या ना वाला सवाल
- **if** – condition सही होने पर चलने वाला हिस्सा
- **else** – condition गलत होने पर चलने वाला हिस्सा
- **else-if** – पहली condition गलत हो, तो अगली जाँचना

### 4. आम गलतफ़हमी
**गलतफ़हमी:** if और else, दोनों हिस्से एक के बाद एक चलते हैं।
**सही बात:** सिर्फ़ एक हिस्सा चलता है: condition सही हो तो if वाला, गलत हो तो else वाला।

### 5. खुद से करके देखो (Practice)
1. ट्रैफ़िक सिग्नल पर रुकने या चलने के फ़ैसले में condition क्या होगी?
2. "संख्या 0 से बड़ी है?" हाँ तो धनात्मक, ना तो ऋणात्मक। संख्या 0 हो तो क्या गड़बड़ होगी?

Example 2
User: Concept: Selection sort | Level: Intermediate

Matrabhāsha:
### 1. आसान भाषा में समझो
Selection sort (हर बार सबसे छोटा चुनकर आगे रखने वाला तरीका) एक sorting algorithm (डेटा को क्रम में लगाने का तरीका) है। हर pass (unsorted हिस्से पर एक चक्कर) में unsorted हिस्से का सबसे छोटा element ढूँढकर उस हिस्से के पहले element से swap (आपस में जगह बदलना) किया जाता है।
[29, 10, 14, 37, 13] पर पहले pass के बाद: [10, 29, 14, 37, 13], दूसरे के बाद: [10, 13, 14, 37, 29]। n elements के लिए n-1 passes लगते हैं।

```python
def selection_sort(a):
    n = len(a)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]
```

अंदर वाला loop बचे हिस्से में सबसे छोटे element का index m ढूँढता है। Array पहले से sorted हो, तब भी करीब n²/2 तुलनाएँ होती हैं: time complexity O(n²)। Sorting उसी array में होती है, इसलिए extra memory O(1) है।

### 2. रोज़मर्रा की ज़िंदगी से मिसाल
Shelf पर अलग-अलग ऊँचाई की किताबें हैं। हर बार बची किताबों में से सबसे छोटी चुनो और अगली जगह वाली किताब से अदला-बदली करो।
यह मिसाल कहाँ टूटती है: तुम एक नज़र में सबसे छोटी किताब पहचान लेते हो, algorithm को हर element से तुलना करनी पड़ती है।

### 3. ज़रूरी शब्द (Key Terms)
- **Pass** – unsorted हिस्से पर एक चक्कर
- **Swap** – दो elements की जगह आपस में बदलना
- **In-place** – नया array बनाए बिना उसी array में sorting
- **Stable sort** – बराबर values का आपस का क्रम न बदलना

### 4. आम गलतफ़हमी
**गलतफ़हमी:** Selection sort stable होता है।
**सही बात:** दूर का swap बराबर values का क्रम बदल सकता है: [5a, 5b, 2] पहले pass के बाद [2, 5b, 5a] बन जाता है।

### 5. खुद से करके देखो (Practice)
1. ऊपर वाला code [8, 5, 3, 6] पर चले, तो पहले दो passes के बाद array कैसा दिखेगा?
2. ऊपर वाला code [1, 2, 3, 4] पर a[j] < a[m] वाली तुलना कितनी बार करेगा?
3. अगर code में a[j] < a[m] को a[j] > a[m] कर दें, तो array किस क्रम में sort होगा?
````
