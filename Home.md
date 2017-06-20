I am trying to justify my text and then bold parts of it. But it does not seem to be working for some reason.

Any help is appreciated.

TextViewEx is a custom TextView I found online. It works with another class that uses Strings, which is why I think this is not working.

 public void justifyText(){


    for (int i = 0; i < benchingLinearLayout.getChildCount(); i++) {

        TextViewEx input = ((TextViewEx) benchingLinearLayout.getChildAt(i));
        String string = ((TextViewEx) benchingLinearLayout.getChildAt(i)).getText().toString();
        input.setText(string, true);


    }

}
After I call justifyText() I then call this method to bold all the first word for every TextViewEx.

  public void enlargeFirstWords() {

    for (int i = 0; i < benchingLinearLayout.getChildCount(); i++) {

        TextView input = ((TextView) benchingLinearLayout.getChildAt(i));

        int space = input.getText().toString().indexOf(' ');

        if (space >= 0) {
            Spannable span = new SpannableString(((TextViewEx) benchingLinearLayout.getChildAt(i)).getText());
            span.setSpan(new RelativeSizeSpan(1.2f), 0, space, Spannable.SPAN_EXCLUSIVE_EXCLUSIVE);
            span.setSpan(new android.text.style.StyleSpan(Typeface.BOLD), 0, space, Spannable.SPAN_EXCLUSIVE_EXCLUSIVE);
            input.setText(span);

        }
    }
}
This works when I use regular TextViews, it bolds, just doesnt justify. I think the reason why it doesnt work is because the other class that TextViewEx uses, works with Strings and not Spannables which seems to me that is the issue why it doesnt bold.

My question is if there is anyway to bold and justify.

I tried to call the TextView method of .setText() which accepts Spannables and then it would just skip over the TextViewEx method. But that didnt seem to work.

Thanks!