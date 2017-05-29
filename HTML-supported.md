| HTML Tag        | Android Native Widget           | Supported Style or Properties  |
| :-------------: |:-------------:|-----|
| p, h1, h2, h3, h4, h5, h6      | HNText extends TextView | color, font-size, line-height, font-style, font-weight, text-align |
| img     | HNImg extends ImageView      |   src |
| iframe | WebView      |    src |
| input | EditText      | same as p |
| div | HNDIv extends ViewGroup, or FlexBoxLayout when display=flex is set | display, direction |
| a | HNText extends TextView     | href, same as p |
| br | as "\n"      |  |
| button | Button  |  |

You can see ```com.mozz.htmlnative.ViewTypeRelations``` to check the mapping.