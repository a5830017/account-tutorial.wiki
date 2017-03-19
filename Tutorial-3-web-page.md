## Tutorial 3 web page
- **views**
    
    in file views.py you can create any function or class to make web page respond with user
    
    Example function in view.py :
    
        def addlist(request, account_id):
            account = get_object_or_404(Account, pk=account_id)
            return render(request, "account/addlist.html", {'account': account },)
- **urls**
    in file urls.py use this file to create urls pattern and call function or class in view.py
    
    Example function in urls.py :
        
        urlpatterns = [
            url(r'^(?P<account_id>[0-9]+)/addlist/$', views.addlist, name='addlist'),
        ]

- **template**
    use by views.py use for create static style in web page or create user input
    
    to use template follow this link https://docs.djangoproject.com/en/1.10/intro/tutorial03/#use-the-template-system