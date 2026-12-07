# AI-Task-15

5. Yekun təhlil
1. Arxitektura müqayisəsində 50-ci epoch-un validation loss nəticəsinə görə Model A seçildi (0.3790).
2. Seçilmiş arxitekturanın test Accuracy-si 0.8408, Recall-u 0.0620, F1-i isə 0.1060 oldu.
3. Model A-da 273, Model B-də 1057, Model C-də 12417 öyrədilən parametr var.
4. Arxitektura qrafiklərində 50-ci epoch-da validation və train loss arasındakı ən böyük fərq Model C modelində 0.5300 oldu.
5. Model C-də validation loss ən aşağı qiymətinə 9-ci epoch-da çatdı və son epoch-a qədər 0.2595 yüksəldi. Bu intervalda train loss azalıb və validation loss yüksəlib. Bu, overfitting əlamətidir.
6. Dropout 0.0, 0.2 və 0.5 üçün son validation loss uyğun olaraq 0.6344, 0.5942 və 0.5975 oldu.
7. Bu müqayisədə Dropout 0.2 ən aşağı validation loss (0.5942) ilə seçildi. Onun test F1 nəticəsi 0.1692 oldu.
8. Bütün variantlar arasında son validation loss-a görə Model A daha yaxşı ümumiləşdirmə göstərdi (0.3790).
9. Əksəriyyət sinfini proqnozlaşdıran sadə modelin accuracy-si 0.8479 oldu. Sinif disbalansına görə accuracy müsbət sinfin aşkarlanmasını təkbaşına izah etmir.
10. Növbəti eksperimentdə validation loss əsasında early stopping, sinif çəkiləri və validation dəstində hədd seçimi müqayisə edilə bilər. Hər dəyişikliyin təsirini görmək üçün onları ayrı sınaqlarda tətbiq etmək lazımdır.
