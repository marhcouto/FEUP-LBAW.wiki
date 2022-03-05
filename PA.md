# PA: Product and Presentation

> Project vision.

## A9: Product

The product developped was UNI-Versal, a Collaborative Q&A Web Platform directed to the UPorto's community.

This artifact includes:

- Instructions for installation and use
- Access credentials
- The type of assistance supported by the web application
- Input validation
- Accessibility and usability checklists
- HTML and CSS validation
- Revisions made
- Libraries used and user stories implemented


### 1. Installation

[Product Release](https://git.fe.up.pt/lbaw/lbaw2122/lbaw2106/-/tags/PA)

``` 
docker run -it -p 8000:80 --name=lbaw21XX -e DB_DATABASE=lbaw2106 -e DB_SCHEMA=lbaw2106 -e DB_USERNAME=lbaw2106 -e DB_PASSWORD=RxRjoEut git.fe.up.pt:5050/lbaw/lbaw2122/lbaw2106 
``` 

### 2. Usage

[Product](http://lbaw2106.lbaw.fe.up.pt)  

#### 2.1. Administration Credentials

[Administration Of Users](http://lbaw2106.lbaw.fe.up.pt/moderator/users)
[Administration Of Reports](http://lbaw2106.lbaw.fe.up.pt/moderator/reports)

| E-mail | Password | Name |
| -------- | -------- | -------- |
| up201906086@up.pt   | qazwsxedc | Marcelo Couto
| up201905589@up.pt   | qazwsxedc | João Afonso
| up201907879@up.pt   | qazwsxedc | André Santos

#### 2.2. User Credentials

| Type          | E-mail | Name | Password |
| ------------- | --------- | -------- | -------- |
| moderator | eu.eli12t@up.pt | Inga Bowers  | qazwsxedc |


### 3. Application Help

The way we help our users traverse the platform is by clarity of information rather than quantity. Every button is labeled and built with making the website easy to use in mind. So are all the input fields, as they contain placeholders in order to facilitate the identification of the supposed content they should take.
![Create Question](images/PA_imgs/help.png)

### 4. Input Validation

Inputs are validated using HTML and PHP validators.

#### HTML - Client Side

required makes the input field to be invalid if empty

``` html
<input required class="form-control form-control-lg w-75" id = "title" name = "title" type="text" placeholder="Title">
```

#### PHP - Server Side

use of policies and validate to validate the information received and the action to perform
``` php
    {
        $this->authorize('show', Auth::user());
    
        $user = auth()->user();

        $this->authorize('show', $user);
        $posts = Post::where('id_user', '=', $user->id)->get();
   
        $noRating = array();
        $noAnswers = array();

        foreach($posts as $post){            
            $noRating[$post->id] = $post->no_votes;           
            $noAnswers[$post->id] = Answer::where('id_question', '=', $post->id)->count();
        }

        $request->validate([
            'password' => ['required', new MatchOldPassword],
            'new_password' => ['required'],
            'new_confirm_password' => ['same:new_password'],
        ]);
   
        User::find(auth()->user()->id)->update(['password'=> Hash::make($request->new_password)]);
   
        return redirect()->route('show-profile',['id' => $user->id]);
    }
```


### 5. Check Accessibility and Usability

Accessibility results: 13/18 Usability results: 19/28

[Accessibility](pdfs/accessibility.pdf)

[Usability](pdfs/usability.pdf)
 

### 6. HTML & CSS Validation

There were quite some errors in the HTML pages and a few in the CSS. Reports' pdfs links below.

[HTML Valdation Home Page](pdfs/html-checker-home.pdf)

[HTML Valdation Profile Page](pdfs/html-checker-profile.pdf)

[HTML Valdation Question Creation Page](pdfs/html-checker-createquestion.pdf)

[HTML Valdation All Topics Questions Page](pdfs/html-checker-topics.pdf)

[HTML Validation Moderator Page](pdfs/html-checker-modpage.pdf)

[HTML Validation Question Page](pdfs/html-checker-questionthread.pdf)

[CSS Validation](pdfs/CSS-checker-all.pdf)

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements specification stage.  

### 8. Implementation Details

#### 8.1. Libraries Used

> Include reference to all the libraries and frameworks used in the product.  
> Include library name and reference, description of the use, and link to the example where it's used in the product.  

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below. 
>
> If there are new user stories, also include them in this table. 
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. 

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US01          | US Name 1 | Module A | High/Mandatory | **John Silva**, Ana Alice   |  100%  |
|  US02          | US Name 2 | Module A | Medium/Important | **Ana Alice**, John Silva                 |   75%  | 
|  US03          | US Name 3 | Module B | Low/Optional | **Francisco Alves**                 |   5%  | 
|  US04          | US Name 4 | Module A | Low/Optional | -                 |   0%  | 


---


## A10: Presentation
 
> This artefact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).  
>
> URL to the product: http://lbaw21gg.lbaw.fe.up.pt  
>
> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.


### 2. Video presentation

> Screenshot of the video plus the link to the lbaw21gg.mp4 file  

> - Upload the lbaw21gg.mp4 file to the video uploads' [Google folder](https://drive.google.com/drive/folders/1HDNOZ4y834m7pXgJ0XjNa_ZC26e9-Xge?usp=sharing "Videos folder"). You need to use a Google U.Porto account to upload the video.   
> - The video must not exceed 2 minutes.
> - Include a link to the video on the Google Drive folder.


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..



GROUP2106, 26/01/2022

* André Santos, up201907879@edu.fe.up.pt (editor)
* Marcelo Couto, up201906086@edu.fe.up.pt
* João Afonso, up201905589@edu.fe.up.pt
* Sérgio Estêvão, up201905680@edu.fe.up.pt