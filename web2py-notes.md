# Lots of examples
- http://www.web2py.com/init/default/examples

### Creating new html page and serving it
- Create new view: mypage.html
- Create new controller: mypage.py
- Add code:
`def index():
    response.view='mypage.html'
    return dict()'
`
- View webpage: 127.0.0.1/yourapp/mypage/


### Install packages for web2py
- If using web2py dev, install to your default python normally: pip install packagename

