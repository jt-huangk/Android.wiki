how to get the width or  measuredWidth even we have not call the onCreate

1)
View vStatus = inflate(context, R.layout.xxxxxx, null);

2)use this:

void calculateViewWidth(View view) {
        int wrapContentSpec = MeasureSpec.makeMeasureSpec(MeasureSpec.UNSPECIFIED, MeasureSpec.UNSPECIFIED);
        //only need to call measure() to generate the getMeasuredWidth
        view.measure(wrapContentSpec, wrapContentSpec);
        //if we need to getWidth, we also should call layout（）
        //view.layout(0, 0, view.getMeasuredWidth(), view.getMeasuredHeight());
}
