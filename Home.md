                                                 ## CUSTOMER LAB 6

SRI SAI NIKHIL KANTIPUDI 16292907 crud operations,documentation

AVINASH GANGURI 16293133 crud operation, video

We created a new CRUD API for Customers data with some fields like customer Id, customer Name, customer Email and created methods for adding, deleting, displaying and updating customer details using yargs module.

We created two customer details using the following command

node app.js add -a 1 -b nikhilkantipudi -c kssn897@gmail.com.

![](https://github.com/SriSaiNikhilKantipudi/Customers-Lab6/blob/master/1.png)

we can display particular customer details by a particular id of a customer.

node app.js read -a 1

![](https://github.com/SriSaiNikhilKantipudi/Customers-Lab6/blob/master/2.png)

we can delete particular customer details by a particular id of a customer.

node app.js remove -a 1

![](https://github.com/SriSaiNikhilKantipudi/Customers-Lab6/blob/master/3.png)

we can update particular customer details by a particular id of a customer.

node app.js update -a 1 -b nikhil -c abc@517

![](https://github.com/SriSaiNikhilKantipudi/Customers-Lab6/blob/master/4.png)

Customer details can be stored in jsonfile

![](https://github.com/SriSaiNikhilKantipudi/Customers-Lab6/blob/master/5.png)




 
