# Parameters

* https://sites.google.com/view/lauraepp/parameters
* https://neptune.ai/blog/lightgbm-parameters-guide


# Early Stopping

* nested CV um overfitting aufs val set zu verhindern
* alternative, die weniger compute braucht: 
  * in jedem fold jeden step evaluieren
  * über alle folds berechenen welcher step duchschn. am besten war
  * den step an optimizer zurückgeben

![](https://github.com/tripl3a/wiki/blob/master/early_stopping_cv.png)