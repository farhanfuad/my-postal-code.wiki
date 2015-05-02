##MYPostalCode Installation Guide
People nowadays was just unpredictable so i create 2 .js for unpredictable people. Beside that, Web Developing could be in various way and in the world we stand today, most of developer use JQuery for developing even a simple system. But, I can't say all off the is using JQuery. Some of them might developing in Full HTML & no-JQuery environment.
So here i will give 2 .js file.  
>
1. **mypostalcode.full.js** - Contain JQuery.2.1.3.min.js + mypostalcode.min.js  
2. **mypostalcode.min.js** - Contain Simplified JavaScript + Jquery for MYPostalCode

###Step 1 - Download  
Download the MYPostalCode package first in order to start installing.  
Click Here to [Download MYPostalCode](https://github.com/farhanfuad/my-postal-code/releases/download/v1.0.0/MYPostalCode-v1.0.0.zip).

###Step 2 - Extract The File
Browse the downloaded file in folder you download it.  
Then, Extract it.  
![](https://farm8.staticflickr.com/7777/17152800089_38bc7199c5_o.png)

###Step 3 - Paste in Your System Directory
Copy both mypostalcode folder and demo.php file to your active directory (Preferable Root Directory)  
![](https://farm8.staticflickr.com/7764/17337194642_7606d81ea3_o.png)  
demo.php file given to be reference for you in how to call the MYPostalCode functionality. If you cant catch-up with this guide, later on you can refer back to the demo.php file. I wrote bunch of explaination comment in there.  

###Step 4 - Integration Between Your Form and MYPostalCode
Open up you file in your editor and go for Address Section where you should have 3 input text field or maybe you use List Selection to select the State for example.   
But in this Tutorial i will show to you by using 3 text box.  
**1. Postal Code**  
**2. City**  
**3. State**  

Before anything i will explain first to you that the first thing that you should do is "CALL FOR .js FILE".  
And you should aware as i mention before for 2 different .js file type.     
_**- If your page already in use of JQuery.js in current page or being inherited from other location, Please use mypostalcode.min.js which only contain MYPostalCode Script only.**_
_**- If your system not using any JQuery you should use mypostalcode.full.js**_  
_**- In case it not working, you an try to use the other file vice-versa.**_  
To Make sure of it, find below Html body Tag,
`</body>`
And look below the tag. Usually JQuery being declared at the end of the HTML body.  

> `</div>`

>   `<!-- /#wrapper -->`  
>`</body>`   
>   `<!-- jQuery -->`  
>   `<script src="js/jquery.js"></script>`  
   				`OR`  
>    `<script src="js/jquery-2.1.3.min.js"></script>`  
    				`OR`  
>    `<script src="js/jquery-2.1.3.js"></script>`      
>    `<script src="mypostalcode/js/mypostalcode.min.js"></script>` 
  
>    `<!-- Bootstrap Core JavaScript -->`   
>    `<script src="js/bootstrap.min.js"></script>`  

>    `<!-- Morris Charts JavaScript -->`  
>    `<script src="js/plugins/morris/raphael.min.js"></script>`  
>    `<script src="js/plugins/morris/morris.min.js"></script>`  
>    `<script src="js/plugins/morris/morris-data.js"></script>`   

>`</html>`  
As we can see code example above showing that it included JQuery file. In that case we need to use **mypostalcode.min.js**. Declare it, don't forget the folder name as well. Kindly refer below on how to embed the script in the code.   
>`<script src="mypostalcode/js/mypostalcode.min.js"></script>`

On other case where some people just use Pure HTML,
>`</body>`

>`<!--JQuery-->`
>`<script src="mypostalcode/js/mypostalcode.full.js"></script> `

>`</html>`

This is for example where no Jquery file included. So we need to use **mypostalcode.full.js** to make it fully functioning.
>`<script src="mypostalcode/js/mypostalcode.full.js"></script>`

###Step 5 - Setting Up The Form

After you Download the file and and extract it to your directory, then you include js file for  
This one,
>`<script src="mypostalcode/js/mypostalcode.min.js"></script> `
Or This one,
>`<script src="mypostalcode/js/mypostalcode.full.js"></script> `

Then We will continue to call the **Pre-Defined Attribute Value** to make it work!  
I will use some of my project that have the form and the project using **BootStrap** Enviroment when Jquery is purely involve so i will use `<script src="mypostalcode/js/mypostalcode.min.js"></script> ` to do it.  

Now you have it. I already start integrate the system with MYPostalCode.
>1      `</body>`  
>2       `<!-- jQuery -->`  
>3       `<script src="js/jquery.js"></script>`  

>4       `<!-- Bootstrap Core JavaScript -->`  
>5       `<script src="js/bootstrap.min.js"></script>`  

>6	`<script src="mypostalcode/js/mypostalcode.min.js"></script>`  
>7        `</html>`  

No there you go, i call the .js file on **line 6.**.  
Next we go to my address form,
![](https://farm8.staticflickr.com/7721/16719664943_2ddd742e12_o.png)  
Image above show my form GUI produced by using HTML and JQuery.

>       <div class="row">
  	  <div class="col-lg-12">
    	  <div class="row">
            <div class="<?php echo $sizeformgroup?> col-lg-8">
              <label for="alamat">ALAMAT</label>
                <textarea rows="5" class="form-control" name="alamat" id="alamat"><?php echo $A_alamat?></textarea>
            </div>
            <div class="<?php echo $sizeformgroup?> col-lg-4">
              <label for="poskod">POSKOD</label>
                <input type="text" class="form-control" name="poskod" id="poskod" value="<?php echo $A_poskod?>">
            </div>
            <div class="<?php echo $sizeformgroup?> col-lg-4">
              <label for="bandar">BANDAR</label>
                <input type="text" class="form-control" name="bandar" id="bandar" value="<?php echo $A_bandar?>">
            </div>
            <div class="<?php echo $sizeformgroup?> col-lg-4">
              <label for="bandar">NEGERI</label>
                <input type="text" class="form-control" name="negeri" id="negeri" value="<?php echo $A_negeri?>">
            </div>
  	  </div>
      </div>
    </div>  
The code above is the code for the form i show to you before. What we need to do now is very simple. Just Change attribute value for "id" to **Pre-Define Attribute value**.

**Pre-Define Id Attribute Value** just for only postal code, City and State.  
**1. Postal Code - my_postalcode**  
**2. City - my_city**  
**3. State - my_state**  

The **Pre-Define Id Attribute Value** just for attribute "id" only but not "name".

Now We change the id attribute value for postal code, City and State.  
Postal Code,
>     <div class="<?php echo $sizeformgroup?> col-lg-4">
            <label for="poskod">POSKOD</label>
              <input type="text" class="form-control" name="poskod" id="my_postalcode" value="<?php echo $A_poskod?>">
          </div>

City,
>     <div class="<?php echo $sizeformgroup?> col-lg-4">
            <label for="bandar">BANDAR</label>
              <input type="text" class="form-control" name="bandar" id="my_city" value="<?php echo $A_bandar?>">
          </div>

State,
>      <div class="<?php echo $sizeformgroup?> col-lg-4">
            <label for="bandar">NEGERI</label>
              <input type="text" class="form-control" name="negeri" id="my_state" value="<?php echo $A_negeri?>">
          </div>

Now we have done! You can disable the City and State field if you want.
If have any question or comment kindly drop me 1 for improvement.

