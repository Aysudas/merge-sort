# Veri Yapıları ve Algoritmalar Projeleri

---

## Proje 1 – Insertion Sort

Verilen Dizi:
[22,27,16,2,18,6]

Insertion Sort Aşamaları:

1. [22,27,16,2,18,6]
2. [22,16,27,2,18,6]
3. [16,22,27,2,18,6]
4. [2,16,22,27,18,6]
5. [2,16,18,22,27,6]
6. [2,6,16,18,22,27]

Big-O Gösterimi:
O(n²)

18 sayısı **average case** kapsamındadır çünkü dizinin ortasında yer alır.

---

## Proje 2 – Selection Sort

Verilen Dizi:
[7,3,5,8,2,9,4,15,6]

Selection Sort İlk 4 Adımı:

1. [2,3,5,8,7,9,4,15,6]
2. [2,3,5,8,7,9,4,15,6]
3. [2,3,4,8,7,9,5,15,6]
4. [2,3,4,5,7,9,8,15,6]

---

## Proje 3 – Merge Sort

Verilen Dizi:
[16,21,11,8,12,22]

Merge Sort Aşamaları:

Bölme (Divide) Aşaması:

[16,21,11,8,12,22]
→ [16,21,11] | [8,12,22]

[16,21,11] → [16] | [21,11]
[21,11] → [21] | [11]

[8,12,22] → [8] | [12,22]
[12,22] → [12] | [22]

Birleştirme (Merge) Aşaması:

[21] + [11] → [11,21]  
[16] + [11,21] → [11,16,21]

[12] + [22] → [12,22]  
[8] + [12,22] → [8,12,22]

Son Birleştirme:

[11,16,21] + [8,12,22]
→ [8,11,12,16,21,22]

Sonuç:
[8,11,12,16,21,22]

Big-O Gösterimi:
O(n log n)
# merge-sort
