# Creating Adapter

You can create an Adapter for your RecyclerView using the following information

```java
public class AlbumItemAdapter extends RecyclerView.Adapter<AlbumItemViewHolder> {
    private final MediaSet mSet;
    private final ArrayList<MediaItem> mItems;
    private final DataCompatActivity mContext;

    AlbumItemAdapter(MediaSet set, DataCompatActivity context)
    {
        mSet = set;
        mItems = mSet.getMediaItem(0,mSet.getMediaItemCount());
        mContext = context;
    }

    @Override
    public AlbumItemViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View itemView = LayoutInflater.from(parent.getContext()).inflate(R.layout.albumitem,parent,false);
        return new AlbumItemViewHolder(itemView,mContext);
    }

    @Override
    public void onBindViewHolder(AlbumItemViewHolder holder, int position) {
        holder.bind(mItems.get(position));
    }

    @Override
    public int getItemCount() {
        return mItems.size();
    }

    @Override
    public void onViewRecycled(AlbumItemViewHolder holder) {
        super.onViewRecycled(holder);
        holder.destroy();
    }
}
,,,