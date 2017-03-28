RecyclerView
## 概要
#### 大規模なデータセットに、限定されたウィンドウを提供するための柔軟なビュー
#### ListView、GridViewの仲間

### RecyclerView
 * データを表示するためのスクロール可能なView
RecyclerView.LayoutManager 
 * アイテム用のビューのサイズを計算し配置する

### RecyclerView.Adapter
 * RecyclerViewに表示するデータセットを管理し、アイテム用のViewにデータを紐づける

### RecyclerView.ViewHolder
 * アイテム用のビューとメタデータを保持する

### ListView =RecyclerView + LayoutManager + Recycler + その他もろもろの機能

|機能|ListView|RecyclerView|
|:--|:--|:--|
|区切り線|◯|自分で実装|
|listSelector|◯|x|
|onItemClick|◯|自分で実装|
|choiceMode|◯|x|

|機能|ListView|RecyclerView|
|:--|:--|:--|
|Filter|◯|自分で実装|
|FadingEdge|◯|自分で実装|
|Header, Footer|◯|自分で実装|
|StaggeredGrid|x|◯|


|機能|ListView|RecyclerView|
|:--|:--|:--|
|追加・削除のアニメーション|自分で実装|◯|
|Swipe to Dismiss|自分で実装|◯|
|Drag & Drop|自分で実装|◯|
|横スクロール配置|自分で実装|◯|



### RecyclerViewの一番シンプルな使い方
 * RecyclerView
 * RecyclerView.LayoutManager
 * RecyclerView.Adapter
 * RecyclerView.ViewHolder

 #### RecyclerView + LayoutManager   

 
```
 <?xml version="1.0" encoding="utf-8"?>
<android.support.v7.widget.RecyclerView
xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:id="@+id/recycler_view"
android:layout_width="match_parent"
android:layout_height="match_parent"
app:layoutManager="LinearLayoutManager" />
```

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v7.widget.RecyclerView
xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:id="@+id/recycler_view"
android:layout_width="match_parent"
android:layout_height="match_parent"
app:layoutManager="android.support.v7.widget.LinearLayoutManager" />
```

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v7.widget.RecyclerView
xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:id="@+id/recycler_view"
android:layout_width="match_parent"
android:layout_height="match_parent"
app:layoutManager
=“net.hoge.sample.MyLayoutManager” />

```

#### ViewHolder
```
private static class ViewHolder extends
RecyclerView.ViewHolder {
    static final int LAYOUT_ID = android.R.layout.simple_list_item_1;
    final TextView textView;
    public ViewHolder(View itemView) {
        super(itemView);
        textView = (TextView)
        itemView.findViewById(android.R.id.text1);
    }
}

```


#### Adapter


```
private static class SimpleAdapter extends RecyclerView.Adapter<ViewHolder> {
   
    private final LayoutInflater inflater;
    private final List<String> data;
    private SimpleAdapter(Context context, List<String> data) {
        this.inflater = LayoutInflater.from(context);
        this.data = data;
    }

    @Override
    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        return new ViewHolder(inflater.inflate(ViewHolder.LAYOUT_ID, parent, false));
    }
    @Override
    public void onBindViewHolder(ViewHolder holder, int position) {
        String text = data.get(position);
        holder.textView.setText(text);
    }
    @Override
    public int getItemCount() {
        return data.size();
    }
}


```

#### Activity
```
public class SimpleSampleActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_simple_sample);
        RecyclerView recyclerView = (RecyclerView)findViewById(R.id.recycler_view);
        recyclerView.setHasFixedSize(true);
        List<String> data = new ArrayList<>();
        for (int i = 0; i < 30; i++) {
            data.add("Item : " + i);
        }

        final SimpleAdapter adapter = new SimpleAdapter(this, data);
        recyclerView.setAdapter(adapter);
    }
    private static class ViewHolder extends RecyclerView.ViewHolder {…}
    private static class SimpleAdapter extends RecyclerView.Adapter<ViewHolder> {…}
}

```






