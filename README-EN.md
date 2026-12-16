<a id="readme-top"></a>



<!-- PROJECT LOGO -->
<br />
<div align="center">
  <!-- <a href="https://github.com/othneildrew/Best-README-Template">
    <img src="Camping-Elicrisi.png" alt="Logo" width="80" height="80">
  </a> -->

  <h3 align="center">Camping Elicrisi</h3>

    
  </p>
</div>




<!-- ABOUT THE PROJECT -->
## About The Project

![banner](/public/readmeimgs/image.png)

# Camping Elicrisi –  Camping by the Sea 🏕️🌊

[![it](https://img.shields.io/badge/lang-it-green.svg)](https://github.com/Moonril/camping-elicriso-front-end/blob/main/README.md)

Camping Elicrisi is a web app designed for the complete management of a campsite located just a short walk from the sea. The project incorporates both **front-end** and **back-end** expertise and was developed as a complete exercise in the design, development, and organization of a real-world application.
Visit the front-end demo -> https://camping-elicriso-front-end.vercel.app/

The website is divided into two main sections:
- **Public Area:** dedicated to clients
- **Private Area:** (backoffice) dedicated to the staff

---

## 🌐 Pages (Client-Side)

- **Home**  
  Introduction to the campsite, the founders' philosophy, and the atmosphere of the place

- **Accommodation**  
  An overview of the available lodging options: pitches, bungalows, and glamping

- **Booking**  
  An online booking system to select your accommodation and dates

- **Restaurant**  
  Available menus, opening hours, and the option to reserve a table

- **In the Area** *(under development)*  
  Information on beaches, activities, and experiences in the vicinity of the campsite

- **Contact Us**  
  Phone numbers, email addresses, and other details to get in touch directly with the staff

- **My Bookings**  
  A section where users can enter their booking code to view their reservation details—**no authentication or login required**

---

## 🔒 Backoffice (Admin-Side)

Area reserved for managing core functionalities:
- Viewing and editing reservations
- Managing available accommodations (under development)
- Customer records
- Viewing and editing restaurant reservations
- Updating website content (under development)

⚠️ **Note:** The back office is not currently available online via deployment. To access it, please refer to the installation guide:
- Contact me for a demo.
- Manually create an admin user directly in the **database**
- Or, create one via an API request using **Postman**.
⚠️ **Note 2:** Upon initial setup, the server will contain no data other than empty folders. I plan to implement `@Bean` definitions in the future to populate the accommodations, at the very least.

Here are a few screenshots showing the **Bookings** page in action:

![alt text](/public/readmeimgs/image-11.png)

![alt text](/public/readmeimgs/image-12.png)



---

## 🛠️ Stack

- **Front-End:** HTML, CSS, TypeScript, React, TailwindCSS  
- **Back-End:** Java, PostgreSQL  
- **Testing/API:** Postman

---

## 📁 Final Notes

This project was developed as a synthesis of the skills acquired over several months of study and practice. It represents a real-world, scalable application with significant potential for future expansion.




<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

The entire website is accessible without the need for a login, with the exception of the back-office section, which can be reached by clicking the 'Admin' item in the navbar:
 ![alt text](/public/readmeimgs/image-1.png)

- and after the login:

 ![alt text](/public/readmeimgs/image-2.png)

- through Backoffice:
![alt text](/public/readmeimgs/image-3.png)

## Previews
 Should any issues arise when creating an admin account, here is a brief preview of the back office:

- The back office consists of three pages: **Reservations – Customers – Restaurant**. You can view all reservations/customers, search by number or name, and sort entries by name, status, creation date, or check-in date.
![alt text](/public/readmeimgs/image-4.png)
![alt text](/public/readmeimgs/image-6.png)

- It is possible to change the booking status, and to update the booking and the clients.
![alt text](/public/readmeimgs/image-5.png)
![alt text](/public/readmeimgs/image-7.png)


<p align="right">(<a href="#readme-top">back to top</a>)</p>




<!-- GETTING STARTED -->
## Getting Started

Download both repositories and start the back-end so that requests can be made.

### Prerequisites

* npm
  ```sh
  npm install
  ```

### Installation

For the back-end, you need to have an 'application.properties' file in the 'resources' folder with the following structure:



```sh
spring.application.name=camping-elicriso-progetto-finale-back-end
spring.config.import=file:env.properties

spring.datasource.url=jdbc:postgresql://localhost:5432/camping-elicriso-db
spring.datasource.username=postgres
spring.datasource.password=${postgresql.password}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update

cloudinary.cloud_name=${cloud_name}
cloudinary.api_key=${api_key}
cloudinary.api_secret=${api_secret}

gmail.mail.transport.protocol=smtp
gmail.mail.smtp.auth=true
gmail.mail.smtp.starttls.enable=true
gmail.mail.debug=true
gmail.mail.from=${gmail.from}
gmail.mail.from.password=${gmail.password}
gmail.smtp.ssl.enable=true
gmail.smtp.host=smtp.gmail.com
gmail.smtp.port=587

#jwt durata token in millisecondi. un giorno
jwt.duration=86400000
#almeno 32 caratteri
#firma
jwt.secret=azchefyhijulmkopqrsiuvxyzahcqefx
```

![alt text](/public/readmeimgs/image-9.png)

Additionally, an 'env.properties' file is required in the root folder, with the following structure (insert the properties):

```sh
postgresql.password=

#cloudinary
cloud_name=
api_key=
api_secret=
gmail.password=
gmail.from=
```

![alt text](/public/readmeimgs/image-10.png)



⚠️ **Steps for creating an admin:**
- Route in Postman for creating a user: http://localhost:8080/auth/register
- Body: 
```sh
{
    "name": "string",
    "surname": "string",
    "email": "string", //necessario @
    "username": "string",
    "password": "string"
}
```
- Change the user type from STAFF to ADMIN in pgAdmin 4

![alt text](/public/readmeimgs/image-8.png)


<p align="right">(<a href="#readme-top">back to top</a>)</p>




<!-- ROADMAP -->
## Roadmap

- [ ] Deploy on Vercell
- [ ] Add Payment Page
- [ ] Add Dark mode
- [ ] Add Surroundings Page
- [ ] Expand Info Page
- [ ] Multi-language Support
    - [ ] English
    - [ ] Spanish

<p align="right">(<a href="#readme-top">back to top</a>)</p>





<!-- CONTACT -->
## Contatti

Vincenza Fumarulo - [LinkedIn](https://www.linkedin.com/in/vincenza-fumarulo-486a235a/) - vinni2690@hotmail.com - [LinkGitHubedIn](https://github.com/moonril/)

**Progect Link:**
- Frontend: [https://github.com/Moonril/camping-elicriso-front-end](https://github.com/Moonril/camping-elicriso-front-end)
- Backend: [https://github.com/Moonril/camping-elicriso-progetto-finale-back-end](https://github.com/Moonril/camping-elicriso-progetto-finale-back-end)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Img Pexels](https://www.pexels.com/)
* [GitHub Pages](https://pages.github.com)
* [Font Awesome](https://fontawesome.com)
* [React Icons](https://react-icons.github.io/react-icons/search)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/othneildrew/Best-README-Template.svg?style=for-the-badge
[contributors-url]: https://github.com/othneildrew/Best-README-Template/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/othneildrew/Best-README-Template.svg?style=for-the-badge
[forks-url]: https://github.com/othneildrew/Best-README-Template/network/members
[stars-shield]: https://img.shields.io/github/stars/othneildrew/Best-README-Template.svg?style=for-the-badge
[stars-url]: https://github.com/othneildrew/Best-README-Template/stargazers
[issues-shield]: https://img.shields.io/github/issues/othneildrew/Best-README-Template.svg?style=for-the-badge
[issues-url]: https://github.com/othneildrew/Best-README-Template/issues
[license-shield]: https://img.shields.io/github/license/othneildrew/Best-README-Template.svg?style=for-the-badge
[license-url]: https://github.com/othneildrew/Best-README-Template/blob/master/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/othneildrew
[product-screenshot]: images/screenshot.png
[Next.js]: https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white
[Next-url]: https://nextjs.org/
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://reactjs.org/
[Vue.js]: https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D
[Vue-url]: https://vuejs.org/
[Angular.io]: https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.io/
[Svelte.dev]: https://img.shields.io/badge/Svelte-4A4A55?style=for-the-badge&logo=svelte&logoColor=FF3E00
[Svelte-url]: https://svelte.dev/
[Laravel.com]: https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white
[Laravel-url]: https://laravel.com
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com
[JQuery.com]: https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white
[JQuery-url]: https://jquery.com 
