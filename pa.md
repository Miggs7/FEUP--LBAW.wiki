# PA: Product and Presentation

In this artifact it will be shown everything related to the final version of the product.

## A9: Product

### 1. Installation

Link to the GitLab release : [Here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/commit/d8a253f7f116faade7a891e25d565fb0e9cd5d71)

### Docker instructions 

```
docker run -it -p 8000:80 -e DB_DATABASE="lbaw22132" -e DB_USERNAME="lbaw22132" -e DB_PASSWORD="BKVcQvAU" git.fe.up.pt:5050/lbaw/lbaw22132/lbaw22132
```

### 2. Usage

 URL to the product: https://lbaw22132.lbaw.fe.up.pt  

#### 2.1. Administration Credentials

Administration URL: https://lbaw22132.lbaw.fe.up.pt/manager/1  

| E-mail | Password |
| -------- | -------- |
| example@admin.com    | 1234 |

#### 2.2. User Credentials

| Type          | E-mail  | Password |
| ------------- | --------- | -------- |
| basic account | Harry_Warren3153@nanoff.biz   | 1234 |
| basic account | Bree_Hepburn4560@bauros.biz | 1234

Observation: To test most of the implemented functions you should use one account to bid and other to create and manage auctions.

### 3. Application Help

Application Help has been implemented in the auction page, manager and user profile.

**Example:**

![help button](/images/help1.png)

![help modal](/images/help2.png)

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.

## 4.1 Client-side HTML

* Use of required tag in every input field that was obligatory
* Data type for input fields
* Integers are limited with min and max
* Everything that came from Model would be converted with the use of Blades {}
* Use of patterns to filter inputs

```html

    <div class="form-group">
    <label for="description">Description: </label>
    <input id="description" type="text" class="form-control" name="description" pattern="^[A-Za-z \s*]+$" required>
    @if ($errors->has('description'))
    <span class="error">
        {{ $errors->first('description') }}
    </span>
    @endif
    </div>
```

## 4.2 Server-side Laravel 

```php
    $request->validate(array(
      'name' => 'required|string|max:255',
      'description' => 'required|string|max:255',
      'ending_date' => 'required|date',  
      'starting_bid' => 'required|numeric', 
      'image' => 'required|image|mimes:png,jpg,jpeg|max:2048',
      'ending_date' => 'required|date|after_or_equal:'.$time
    ));
```

The use of validate will check if the providen received data from the request is compatible with the given restrictions.

### 5. Check Accessibility and Usability

Accessibility: https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/checklists/Checklist%20de%20Acessibilidade.pdf <br>
Usability: https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/checklists/Checklist%20de%20Usabilidade.pdf  

### 6. HTML & CSS Validation

HTML: https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/validator/home.pdf<br>
CSS: https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/validator/css.pdf

### 7. Revisions to the Project

#### A2: Actors and User stories

Some new user stories were added like this one

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|NEW             | Log-out   | M01 | High                           | Miguel Tavares             | 100%   |
|  NEW           | AuctionList | M04 | Medium                     | Miguel Tavares             |  100%  |
|  NEW           | Delete Account     | M01 | Medium                      |  Miguel Tavares      |   100%  |

#### A7: Web Resources Specification

OpenAPI got a new version that you can check [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/a7_openapi.yaml), also after some feedback received after the delivery M02 hasn't been used due to the fact that it would increase the complexity of the development of the product.

Most of the original vision of the project was kept, only some minor changes were made to the database to facilitate the creation of some functions needed for the product.

### 8. Implementation Details

#### 8.1. Libraries Used



|  Name              | Reference                          | Description of the use                          | Example  
|--------------------|------------------------------------|-------------------------------------------------|----------|
| Bootstrap          |  https://getbootstrap.com/         | All frontend was made using frontend toolkit.   | https://lbaw22132.lbaw.fe.up.pt |   
| Bootstrap Icons    | https://icons.getbootstrap.com/    | SVG icons were used from this library           | https://lbaw22132.lbaw.fe.up.pt/user/1  |   
|  Fontawesome       | https://fontawesome.com/           | Icons and fonts were used from this library     | https://lbaw22132.lbaw.fe.up.pt/auction/1 |  
|  Laravel           |  https://laravel.com/              | This PHP framework was used for the backend     | https://lbaw22132.lbaw.fe.up.pt |  

#### 8.2 User Stories

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US01          | Sign-in   | M01 | High                           | Miguel Tavares             |  100%  |
|  US02          | Sign-up   | M01 | High                           | Miguel Tavares             |  100%  | 
|NEW             | Log-out   | M01 | High                           | Miguel Tavares             | 100%   |
| NEW            | Recover password | M01 | High | Miguel Tavares | 100% |
|  US11          | See Home  | M05 | High                           | Miguel Tavares             | 100%   | 
|  US12          | Search    | M04 | High                            | Miguel Tavares                         |  25%  | 
|  US13          | Check Current Bid     | M04 | High               | Miguel Tavares                          |   100%  | 
|  US14          | View Auction     | M04 | High                | Miguel Tavares             |   100%  | 
|  US15          | See About     | M05 | Medium                   | Miguel Tavares             |   100%  | 
|  US16          | Check FAQs     | M05  | Medium                  | Miguel Tavares             |   100%  | 
|  US17          | Consult Contacts     | M05  | Medium            | Miguel Tavares       |   100%  | 
|  US18          | View Description      | M04 | Medium           | Miguel Tavares       |   100%  | 
|  US19          | Review     | M03 | High                      |   Miguel Tavares                      |   100%  | 
|  US21          | Start Auction     | M04 | High                | Miguel Tavares|   100%  | 
|  US22          | Monitor    | M04 | Medium                      |  Miguel Tavares          |   100%  | 
|  US23          | Statistics     | M04 | Medium                      | Miguel Tavares                         |   100%  | 
|  US24          | Remove Auction     | M04 | High              |  Miguel Tavares          |   100%  | 
|  US25          | Manage Winning Bid      | M04 | High                      |   Miguel Tavares                       |   100%  | 
|  US26          | Review     | M03 | High                      | Miguel Tavares                         |   100%  | 
|  NEW           | AuctionList | M04 | Medium                     | Miguel Tavares             |  100%  |
|  US31          | Bidding     | M04 | High                      |  Miguel Tavares                        |   100%  | 
|  US32          | Cancel bid     | M04 | Low                      |                          |   0%  | 
|  US33          | Review     | M03 | High                      |  Miguel Tavares                        |   100%  | 
|  US34          | View Statistics     | M04 | Medium                      | Miguel Tavares                          |   100%  | 
|  US35          | View Profile     | M01 | High                      |  Miguel Tavares      |   100%  | 
|  US36          | Edit Profile     | M01 | High                      |  Miguel Tavares      |   100%  |
|  US37          | Watchlist     | M03 | Medium                      |  Miguel Tavares      |   100%  |
|  NEW           | Delete Account     | M01 | Medium                      |  Miguel Tavares      |   100%  |
|  US41          | Cancel Auction     | M05 | High                      |  Miguel Tavares      |   100%  |
|  US42          | Ban User     | M05 | High                      |  Miguel Tavares      |   75%  |
|  US43          | Moderate Auction     | M03 | High                      |  Miguel Tavares      |   100%  |
|  US44          | List Users     | M05 | High                      |  Miguel Tavares      |   100%  |

---

## A10: Presentation

In this artifact you can find everything related to the product presentation.
 
### 1. Product presentation

The purpose of this project was to build a web application forn an online auction. 
In order to be diverse in the type of auctions, multiple categories exist.

The UI is responsive since it works on both mobile and desktop browsers.
The users who are interested in the auctions can bid or even added them to their Watchlist, users are splitten as :Managers, unauthenticated and authenticated users(inside the auctions they are splitten between bidder and auctioneer).

URL to the product: http://lbaw22132.lbaw.fe.up.pt  

You can find the slides used in the presentation [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/presentation/LBAW_Slides.pdf).

### 2. Video presentation

![video_screencap](/images/video.png) 

The video has been uploaded to Moodle.

---

## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP22132, 19/12/2022

* Miguel Tavares, up202002811@up.pt (Editor)
* Gonçalo Ferreira, up202004761@up.pt
* Domingos Santos, up201906680@up.pt 
* João Félix , up202008867@up.pt
