## Background:

only set the right margin(eg. 10dp) for a view, but when we see the real effect, it seems it also has the left margin and right margin
and the value is lile 5dp = 10dp/2.

` <RelativeLayout
                android:layout_width="match_parent"

                android:layout_height="match_parent"

                android:gravity="center"

                android:visibility="visible">

        <RelativeLayout

            android:layout_marginEnd="10dp"  
       
            android:layout_centerHorizontal="true">

        </RelativeLayout>
     
</RelativeLayout>`




## Reason:


## Action:





