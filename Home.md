Welcome to the RecyclerViewAdapter wiki!
使用方法：
  让你的adapter继承BaseRVAdapter，重写其中的抽象方法，setMoreListerner是设置加载更多的方法，setOnRVItemClickListener是设置item的点击事件。
注意：如果你的item是多种布局的，记得在activity中调用adapter的setIsShowFootView(true)；否则会报错，或者多布局不显示。
     如果是单一布局的item，在adapter中getDisplayType方法空实现就行。setIsShowFootView(true)同样不应该调用。
     默认在不加载更多时，footview是不在显示的，如果你想在没有更多时也显示一个footview需要调用setIsAlwaysShowFootView(true);
