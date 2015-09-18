        
##Showing and hiding toolbar and floating button:
![ultimate_recyclerview](https://bytebucket.org/marshalchen/images/raw/b93b542a517f7c32a72010813c82fdd9c2b97857/ultimaterecyclerview/ultimate_recyclerview4.gif)
```java
  ultimateRecyclerView.setScrollViewCallbacks(new ObservableScrollViewCallbacks() {
            @Override
            public void onScrollChanged(int scrollY, boolean firstScroll, boolean dragging) {           
             }
            @Override
            public void onDownMotionEvent() {
            }
            @Override
            public void onUpOrCancelMotionEvent(ObservableScrollState observableScrollState) {
                if (observableScrollState == ObservableScrollState.DOWN) {
                     ultimateRecyclerView.showToolbar(toolbar, ultimateRecyclerView,getScreenHeight());
                } else if (observableScrollState == ObservableScrollState.UP) {
                      ultimateRecyclerView.hideToolbar(toolbar,ultimateRecyclerView,getScreenHeight());
                } else if (observableScrollState == ObservableScrollState.STOP) {
                }
            }
        });        
 ```

## FloatingActionsMenu

To create my own FloatingActionsMenu, but there's no way to set it to recycler view. The only method is setDefaultFloatingActionButton, but it is for one button. This method is commented out in library code:
```java
   public void setCustomFloatingActionView(View customFloatingActionView) {
      this.floatingActionMenu = floatingActionMenu;
    }
```

###Edit the layout file:
```xml
  app:recyclerviewFloatingActionView="@layout/custom_fab_view"
```

###To make it to be enabled on the floating action menu
```java

FloatingActionsMenu floatMenu = (FloatingActionsMenu) ultimateRecyclerView.getCustomFloatingActionView();
for (int i = 0; i < floatMenu.getChildCount(); i++) {
    FloatingActionButton button = (FloatingActionButton) floatMenu.getChildAt(i);
    switch (button.getId()) {
        case R.id.buttonOne:
            button.setOnClickListener(new View.OnClickListener() {@Override
                public void onClick(View view) {
                    Toast.makeText(MainActivity.this, "ONE PRESSED", Toast.LENGTH_SHORT).show();
                }
            });
            break;
        case R.id.buttonTwo:
            button.setOnClickListener(new View.OnClickListener() {@Override
                public void onClick(View view) {
                    Toast.makeText(MainActivity.this, "TWO PRESSED", Toast.LENGTH_SHORT).show();
                }
            });
            break;
        case R.id.buttonThree:
            button.setOnClickListener(new View.OnClickListener() {@Override
                public void onClick(View view) {
                    Toast.makeText(MainActivity.this, "THREE PRESSED", Toast.LENGTH_SHORT).show();
                }
            });
            break;
        default:
            break;
    }
}

```