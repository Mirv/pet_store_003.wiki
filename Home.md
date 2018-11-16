_Under construction_

## Welcome to the Pet Store

User curated demo app for people seeking pets ... because who doesn't need another pet?

## Features demonstrated

_Note all the view code is in HAML markup language - but is served in html by the template system_

- Implemented bootstrap for css styling with jquery support served by CDN - [Link](https://github.com/Mirv/pet_store_003/blob/dbe8276f629141870538f011fe251dbbc9016911/app/views/layouts/application.html.haml#L12)
- User registration / Login using devise gem inherited by all controllers. Controller - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/controllers/application_controller.rb#L9)
- Null pattern user class implemented using object inheritance. Controller - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/controllers/application_controller.rb#L13), Model - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/models/anonymous_user.rb#L1)
- Scopes based on user login & ownership - Notice on live app, the demo lists will have an edit button one user.
- User permissions using pundit gem. login as `b@test.com` & notice that entries belonging to `a@test.com` don't display an edit button. Demo - [Link](https://pet-shop-003-mirv.c9users.io/pets), Controller - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/controllers/pets_controller.rb#L8), Policy - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/policies/pet_policy.rb#L18), View code - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/views/pets/index.html.haml#L27)

- Seeding & factory name generators from pre-existing gem libraries - [Link](https://github.com/Mirv/pet_store_003/blob/master/db/seeds.rb)
- Optimizing status's via enum typing.  Pet Model - [Link](https://github.com/Mirv/pet_store_003/blob/2db934cfb9c4c0a61f498934d6b72d44426316c1/app/models/pet.rb#L2) 

