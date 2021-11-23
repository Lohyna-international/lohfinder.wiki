# Intro

Django REST framework is a powerful and flexible toolkit for building Web APIs.

Some reasons you might want to use REST framework:

* The Web browsable API is a huge usability win for your developers.
* Authentication policies including packages for OAuth1a and OAuth2.
* Serialization that supports both ORM and non-ORM data sources.
* Customizable all the way down - just use regular function-based views if you don't need the more powerful features.
* Extensive documentation, and great community support.
* Used and trusted by internationally recognised companies including Mozilla, Red Hat, Heroku, and Eventbrite.

# Cheatsheet
1. views.py - contains the main bussines logic (responds to controllers in asp.net). There are usualy two types of views: function based nad class based. Since we will use it generally as proxy server, we will  use function based views. Each view name should responds to the url in utls.py. When you use a parameters, please add parameter name as parameter to the controller function. Name should match the one mentioned in url.py

2. urls.py - contains url patterns for each HTTP request. This is the place where url addres is mapping with proper controllers in views.py

parametrized urls:

`path('articles/<int:year>/', views.year_archive)`

`path('articles/<int:year>/<int:month>/', views.month_archive)`

`path('articles/<int:year>/<int:month>/<slug:slug>/', views.article_detail)`

3. settings.py - configuration file containing information about dependenicies, django apps, pathes, internalization etc.
4. tests.py - contains tests
5. note: by default all django application are running in 8000 port

There are much more things too cover like admin page, models etc. I will omit this part since we do not use it in our project.
For reference please see:

https://www.django-rest-framework.org/

https://docs.djangoproject.com/en/3.2/