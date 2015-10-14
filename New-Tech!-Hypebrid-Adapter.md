This adapter will allow you to combine both adapter mechanism to show them on the screen at a time!

[sample code](https://github.com/cymcsg/UltimateRecyclerView/blob/dev/UltimateRecyclerView/app/src/main/java/com/marshalchen/ultimaterecyclerview/demo/TestAdvancedAdmobActivity.java) 

Highlighted from the most important piece.

```java
BiAdAdapterSwitcher imple_switch_view(){


  final adap adp1 = new adap(createadmob(), false, 33, new ArrayList<String>(),
                new AdmobAdapter.AdviewListener() {
                    @Override
                    public RelativeLayout onGenerateAdview() {
                        return createadmob();
                    }
                });


        final regular adp2 = new regular(new ArrayList<String>());


        final BiAdAdapterSwitcher switchable = new BiAdAdapterSwitcher(rv, adp2, adp1);
        return switchable;


}


```

Highlighted from the most important piece.
```java

        /**
         *  example implementation enhancement of list view
         */


        bi_sw = imple_switch_view(ultimateRecyclerView)



                .onEnableRefresh(100)
                .EnableAutoDisableLoadMoreByMaxPages()
                .onEnableLoadmore(R.layout.custom_bottom_progressbar, 4000, new BiAdAdapterSwitcher.onLoadMore() {
                    @Override
                    public boolean request_start(int current_page_no, int itemsCount, int maxLastVisiblePosition, BiAdAdapterSwitcher this_module) {
                        this_module.load_more_data(SampleDataboxset.newList(50));
                        //test the max pages
                        bi_sw.setMaxPages(3);
                        return true;
                    }
                })

        .init(true or false)





```