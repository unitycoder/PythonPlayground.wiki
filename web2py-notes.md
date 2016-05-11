### Creating new html page and serving it
- Create new view: mypage.html
- Create new controller: mypage.py
- Add code:
`def index():
    response.view='mypage.html'
    return dict(message=T("Hello World"))`
- View webpage: 127.0.0.1/yourapp/mypage/