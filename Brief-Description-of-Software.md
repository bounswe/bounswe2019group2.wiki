## Description

This software is a small demonstration of the main project. It aims to provide the basic functionality of a trading application. These functionalities are displaying a list of most-known parities, their current and historical exchange rates and creating, deleting, listing manual investments and displaying their related profits individually or in the aggregated form. Besides this trading platform-specific functionalities, since manual investments are done by users, this software provides basic sign-up and sign-in functionalities. 

Our application is online and can be found at [traiders-practice.tk](http://traiders-practice.tk).

Below, you may see the complete list of endpoints our application provides to the users:

### Registration and Login

*  Register at [api.traiders-practice.tk/register](http://api.traiders-practice.tk/register)
*  Log in at [api.traiders-practice.tk/login](http://api.traiders-practice.tk/login)

### Parity Rates

*  Get current exchange rate of the given parity at [api.traiders-practice.tk/parity](http://api.traiders-practice.tk/parity)
*  Get historical exhange rate of the given parity at [api.traiders-practice.tk/parity/<date>](http://api.traiders-practice.tk/parity/<date>)
*  Display all parities that exist in the system at [api.traiders-practice.tk/parity/list](http://api.traiders-practice.tk/register)

### Manual Investments

*  Create, delete and list manual investments at [api.traiders-practice.tk/investments](http://api.traiders-practice.tk/investments)
*  Get your profit for a specific investment at [api.traiders-practice.tk/investments/profit](http://api.traiders-practice.tk/investments/profit)
*  Get your total profit from all the investments you've made at [api.traiders-practice.tk/investments/total_profit](http://api.traiders-practice.tk/investments/total_profit)

### Documentation
*  If you need more information, you may find it at [api.traiders-practice.tk/doc](http://api.traiders-practice.tk/doc)
