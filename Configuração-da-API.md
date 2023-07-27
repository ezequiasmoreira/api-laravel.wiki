**Para configurar o projeto é necessário seguir os passos abaixo:**

1° baixar a versão mais atual do xampp ( já vem com o php 7) https://www.apachefriends.org/pt_br/download.html

2° acessar site do composer e baixar e instalar https://getcomposer.org/

3° baixar/clonar este projeto

4° Abrir algum terminal pode ser o CMD e eealizar os passos:

 (Autenticação) Realizar os passos que estão na URL : https://blog.pusher.com/laravel-jwt/

 composer global require "laravel/installer"  

 composer require tymon/jwt-auth:dev-develop --prefer-source

 php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"

 php artisan jwt:secret

5° Instalar dependências para usar os enunshttps://github.com/myclabs/php-enum

composer require myclabs/php-enum 
composer require bensampo/laravel-enum

6° Instalar dependências para usar os exceptions  https://sentry.io/for/laravel/?utm_source=google&utm_medium=cpc&utm_campaign=9779875598&content=446045252099&utm_term=+laravel%20+exceptions&gclid=Cj0KCQjw6ar4BRDnARIsAITGzlB_yKAkE2Uh4PJI-G6T05gSNhdJn7kQqLyWRnF2599z1h4mWHEPEesaAsZNEALw_wcB

7º Instalar o cors para usar a api 

composer require fruitcake/laravel-cors

composer require sentry/sentry-laravel


Após instalar o JWT, as dependencias do composer, os enuns e as exceptions, deve realizar os passos abaixo

a) iniciar o servidor do xampp

b) acessar o phpmyadmin em http://localhost

c) criar um banco de dados

d) no projeto copiar o arquivo .envexemplo para um arquivo chamado .env e alterar o nome do banco de dados para o banco que foi criado.


**criar o banco**

php artisan migrate

**Executar o projeto**

php artisan serve

Só começar a desenvolver.