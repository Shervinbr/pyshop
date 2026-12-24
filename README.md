![img_2.png](imPyShop - Vinyl Record Shop
A Django learning project inspired by Project 3 of Mosh's Python tutorial.
PyShop displays a vinyl record catalogue with product names, prices, and images. Products and offers can be maintained through Django's administration interface.
Project status: Local catalogue prototype. Shopping and public deployment are not complete.
Features
•	Product cards styled with Bootstrap.
•	Product names, images, and prices displayed to two decimal places.
•	Responsive layout with three columns on medium and larger screens.
•	Empty-catalogue message when no products exist.
•	SQLite storage for products, offers, and admin accounts.
•	Django admin tools for adding, editing, and deleting products and offers.
•	Shared page layout through base.html and template inheritance.
•	An "Add to cart" button as a placeholder for future shopping functionality.
Technology
Component	Technology
Backend	Python and Django
Frontend	HTML, Django templates, Bootstrap 5.3.9
Database	SQLite
Development environment	PyCharm on Windows
Version control	Git and GitHub
	


Run locally on Windows
Use PowerShell or PyCharm's Terminal. Run commands from the outer project folder containing manage.py.

-	Downloading the project
git clone https://github.com/Shervinbr/pyshop.git
cd pyshop


-	Create and activate a virtual environment
py -m venv .venv
.\.venv\Scripts\Activate.ps1

If PowerShell blocks activation, use the environment's Python directly in subsequent commands:
.\.venv\Scripts\python.exe -m pip install Django==6.1.3

-	Install Django
With the virtual environment active:
python -m pip install Django==6.1.3

This version matches the inspected local installation; it must be available from your package source and compatible with your Python version. If pip cannot find it, verify the version used by the project owner before choosing a replacement.
-	Create private local settings
Inside the inner pyshop folder, alongside settings.py, create a file named exactly:
local_settings.py

Generate a new key locally:
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"

In pyshop/local_settings.py, add:
SECRET_KEY = "paste-your-generated-key-here"
The main settings file imports this value:
from .local_settings import SECRET_KEY

Keep the generated key private. The local settings file is excluded from Git.
-	Initialize the database
python manage.py migrate

This applies the included migrations and creates a local SQLite database. The repository does not include the original database or sample records, so a fresh installation starts with an empty catalogue.
-	Create an administrator
python manage.py createsuperuser

Follow the username, email, and password prompts. Password characters are deliberately invisible while typing.
-	Check and start the application
python manage.py check
python manage.py runserver

Open:
•	Catalogue: http://127.0.0.1:8000/products/
•	Admin: http://127.0.0.1:8000/admin/
•	Root address: http://127.0.0.1:8000/
Add records to the shop
1.	Sign in to the admin page.
2.	Select Products, then Add.
3.	Enter the record's name, price, stock quantity, and image URL.
4.	Save and refresh the catalogue.
Offers have code, description, and discount fields and can be managed through admin. They are not currently applied to product prices or checkout.


Give another person catalogue access
An administrator can create a separate user, enable Staff status, and assign the product view, add, and change permissions. Grant delete only if needed. Superuser access is not required for catalogue maintenance.
These permissions apply to all products. Restricting contributors to their own entries would require ownership fields and additional permission logic.
Remote users need access to a running, reachable deployment. Sending a localhost address does not make the application available on someone else's computer.
 


 

Project structure
Path	Responsibility
manage.py	Django management commands
pyshop/settings.py	Project configuration
pyshop/local_settings.py	Private key configuration; created locally
pyshop/urls.py	Project URL routing
products/models.py	Product and offer models
products/views.py	Catalogue view and draft cart view
products/urls.py	Product URL routing
products/admin.py	Product and offer admin configuration
products/templates/base.html	Shared HTML layout and Bootstrap
products/templates/index.html	Product cards
products/migrations/	Database schema history
db.sqlite3	Local database; excluded from Git
.gitignore	Files excluded from version control


Database
The application uses SQLite, stored locally in db.sqlite3.
The current code stores prices and discounts in FloatField fields, stock in an IntegerField, and image URLs in a CharField.
Shopping functionality and roadmap
The current "Add to cart" button does not add products to a cart.
A draft session-based add_to_cart view exists in products/views.py, but it is not wired into the product URL configuration or the HTML button. 
Troubleshooting
Problem	Check
manage.py cannot be found	Run the command from the outer project folder containing manage.py.
No module named django	Activate the correct virtual environment and install Django.
No module named pyshop.local_settings	Create local_settings.py beside settings.py; include the final s.
no such table	Run python manage.py migrate.
Root URL returns 404	Open /products/ instead.
Catalogue is empty	Add products through admin; original data is not in GitHub.
Image does not load	Check that its URL opens an image directly and permits external loading.
Password prompt appears frozen	Type the password and press Enter; input is intentionally hidden.
Cart button does nothing	It is currently a visual placeholder.









•	How are the data changes applied to the data store?
In my project, Django applies data changes to an SQLite database which translates Python operations into SQL.
When an administrator adds, edits, or deletes a product through Django’s admin interface, Django validates the submitted form and uses the ORM to save the change in db.sqlite3.

•	How is the user input translated to changes in the data?
Django takes the values entered in the admin form, converts them into the appropriate Python values, and saves them to the matching database fields.
•	Can I change a product’s name or price from the terminal?
Yes. Django’s interactive shell lets you update products directly using Python.
From the project folder containing  manage.py, run:
python manage.py shell

Import the product model and list the existing products:
from products.models import Product

list(Product.objects.values("id", "name", "price"))

Select a product using its ID, then change its name, price, or both:

product = Product.objects.get(id=1)

product.name = "Dvořák — Symphony No. 9"
product.price = 34.99
product.save()

Assigning the new values changes the Python object. Calling product.save() writes those changes to the SQLite database. Refresh the catalogue page to see the updated information.



To leave the shell:
exit()

If you stopped the development server before opening the shell, restart it:
python manage.py runserver
g_2.png)