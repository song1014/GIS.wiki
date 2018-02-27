1、FeatureClass.Search(null,false);在使用FeatureCursor遍历要素时，第二个参数一定是false，否则会导致获取的要素改变；
2、FeatureClass.Update(null,false),报错Objects in this class cannot be updated outside an edit session，原因可能是权限不足，也可能是未开启编辑，还可能是featureclass在拓扑里；
