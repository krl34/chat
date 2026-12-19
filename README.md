# chat

Практическое занятие 7: Индивидуальный проект — CRUD-приложение на Spring Boot (Часть 1)
Введение

Начиная с этого занятия вы строите собственный индивидуальный проект, который завершите на занятии 8. Каждый студент выбирает свою тематику (по номеру в группе) и оформляет приложение в собственном визуальном стиле. Итоговое приложение — веб-сервис на Spring Boot с интерфейсом на Thymeleaf, позволяющий добавлять, просматривать, редактировать и удалять записи в одной таблице базы данных.

На этом занятии вы делаете базовую версию приложения — без входа в систему и ролей (это добавится на занятии 8).
Часть 1. Создание проекта
Задание 1.1. Spring Initializr

Сгенерируйте на start.spring.io проект:

    Project: Maven, Language: Java, Spring Boot: 3.5.x
    Group: mpt.it, Artifact: свободное имя по вашей теме (например, books-app)
    Java: 21

Зависимости: Spring Web, Spring Data JPA, Thymeleaf, H2 Database, Spring Boot DevTools.

Распакуйте, откройте в IDE, убедитесь, что ./mvnw spring-boot:run запускает приложение на порту 8080.
Часть 2. Выбор индивидуальной темы
Задание 2.1. Своя тематика

Выберите тему по своему номеру в группе (или по указанию преподавателя):
№ 	Тематика 	Название таблицы 	Столбцы таблицы
1 	Книги 	books 	id, title, author, year
2 	Сотрудники 	employees 	id, full_name, position, salary
3 	Занятия 	lessons 	id, subject, teacher, weekday
4 	Заказы 	orders 	id, client_name, product, order_date
5 	Посещения 	attendance 	id, person_name, event, date
6 	Контакты 	contacts 	id, name, phone, email
7 	Оборудование 	equipment 	id, item_name, purchase_date, status
8 	Билеты 	tickets 	id, event_name, buyer_name, seat_number
9 	Пациенты 	patients 	id, name, birth_date, diagnosis
10 	Проекты 	projects 	id, project_name, manager, deadline
11 	Товары 	products 	id, name, price, stock_quantity
12 	Автомобили 	cars 	id, owner_name, model, last_service_date
13 	Фильмы 	movies 	id, title, genre, release_year
14 	Туры 	tours 	id, destination, price, departure_date
15 	Финансовые операции 	transactions 	id, type, amount, date
16 	Питомцы 	pets 	id, owner_name, pet_name, species
17 	Отзывы 	reviews 	id, user_name, product, rating
18 	Оценки 	grades 	id, student_name, subject, grade
19 	Платежи 	payments 	id, payer, amount, payment_date
20 	Публикации 	publications 	id, title, journal, year
21 	Заявки на отпуск 	vacations 	id, employee, start_date, end_date
22 	Курсы 	courses 	id, title, teacher, hours
23 	Домашние задания 	assignments 	id, title, due_date, status
24 	Аренда квартир 	rentals 	id, address, rooms, monthly_price
25 	Медицинские услуги 	medical_services 	id, service_name, price, duration
26 	Меню 	menu_items 	id, dish_name, category, price
27 	Мероприятия 	events 	id, name, location, event_date

Запишите выбранную тему — она понадобится и на занятии 8.
Часть 3. Модель и доступ к данным
Задание 3.1. Entity

Создайте JPA-сущность под вашу таблицу (пример для темы «Книги»):

package mpt.it.app.model;

import jakarta.persistence.*;

@Entity
@Table(name = "books")
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String author;
    private Integer year;

    public Book() {}

    public Book(String title, String author, Integer year) {
        this.title = title;
        this.author = author;
        this.year = year;
    }

    // геттеры и сеттеры для всех полей
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
    public Integer getYear() { return year; }
    public void setYear(Integer year) { this.year = year; }
}

Замените поля на столбцы вашей темы из таблицы выше.

В src/main/resources/application.properties:

spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true

Задание 3.2. Repository и Service

package mpt.it.app.repository;

import mpt.it.app.model.Book;
import org.springframework.data.jpa.repository.JpaRepository;

public interface BookRepository extends JpaRepository<Book, Long> {
}

package mpt.it.app.service;

import mpt.it.app.model.Book;
import mpt.it.app.repository.BookRepository;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class BookService {

    private final BookRepository repository;

    public BookService(BookRepository repository) {
        this.repository = repository;
    }

    public List<Book> findAll() { return repository.findAll(); }
    public Book save(Book book) { return repository.save(book); }
    public Book findById(Long id) { return repository.findById(id).orElse(null); }
    public void deleteById(Long id) { repository.deleteById(id); }
}

Часть 4. Веб-интерфейс на Thymeleaf
Задание 4.1. Контроллер

package mpt.it.app.controller;

import mpt.it.app.model.Book;
import mpt.it.app.service.BookService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
@RequestMapping("/items")
public class BookWebController {

    private final BookService service;

    public BookWebController(BookService service) { this.service = service; }

    @GetMapping
    public String list(Model model) {
        model.addAttribute("items", service.findAll());
        model.addAttribute("item", new Book());
        return "items";
    }

    @PostMapping("/save")
    public String save(@ModelAttribute Book item) {
        service.save(item);
        return "redirect:/items";
    }

    @GetMapping("/edit/{id}")
    public String editForm(@PathVariable Long id, Model model) {
        model.addAttribute("item", service.findById(id));
        model.addAttribute("items", service.findAll());
        return "items";
    }

    @GetMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        service.deleteById(id);
        return "redirect:/items";
    }
}

Задание 4.2. Шаблон items.html

Создайте src/main/resources/templates/items.html с формой добавления/редактирования и таблицей всех записей (по образцу из лекции 7, часть 8 — th:each, th:field, th:object). Адаптируйте поля формы и колонки таблицы под вашу тему.

<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Моё приложение</title>
    <link rel="stylesheet" th:href="@{/css/style.css}">
</head>
<body>

<h2>Список записей</h2>

<form th:action="@{/items/save}" th:object="${item}" method="post">
    <input type="hidden" th:field="*{id}"/>
    <!-- поля формы под вашу тему -->
    <button type="submit">Сохранить</button>
</form>

<table>
    <thead><tr><!-- заголовки колонок под вашу тему --></tr></thead>
    <tbody>
    <tr th:each="i : ${items}">
        <!-- ячейки под вашу тему -->
        <td>
            <a th:href="@{/items/edit/{id}(id=${i.id})}">Редактировать</a>
            <a th:href="@{/items/delete/{id}(id=${i.id})}"
               onclick="return confirm('Удалить?')">Удалить</a>
        </td>
    </tr>
    </tbody>
</table>

</body>
</html>

Задание 4.3. Индивидуальное CSS-оформление

Обязательное условие: создайте собственный файл src/main/resources/static/css/style.css и оформите страницу в уникальном визуальном стиле, соответствующем вашей теме (например, тёплые тона для темы «Книги», технические цвета для темы «Оборудование» и т.д.). Не используйте Bootstrap или другой готовый фреймворк — оформление должно быть вашим собственным.
Часть 5. Проверка работы
Задание 5.1. Демонстрация CRUD

Запустите приложение, откройте http://localhost:8080/items и продемонстрируйте:

    добавление новой записи через форму;
    отображение всех записей в таблице;
    редактирование существующей записи;
    удаление записи.

Сделайте скриншот итоговой страницы для отчёта.
Контрольные вопросы

    Что делает spring.jpa.hibernate.ddl-auto=update?
    Зачем нужен JpaRepository, если вы не написали ни одного SQL-запроса?
    Что делает th:object в форме Thymeleaf?
    Чем отличается th:field="*{id}" от обычного name="id" в HTML-форме?
    Что означает redirect:/items в возвращаемой строке контроллера?
    Почему @GetMapping("/delete/{id}") — не самый правильный REST-подход для удаления (в идеале это должен быть DELETE-запрос)? Почему здесь он всё же используется?

Что сдать по итогам занятия

    Работающее Spring Boot приложение с CRUD для выбранной темы;
    собственный CSS-файл с уникальным оформлением;
    ответы на контрольные вопросы.

Этот проект продолжится на занятии 8 — не удаляйте и не пересоздавайте его.


Практическое занятие 8: Аутентификация и роли — Spring Security (Часть 2)
Введение

Вы продолжаете проект, начатый на занятии 7. Сегодня добавляете в него регистрацию, вход в систему и два уровня доступа: USER может только просматривать таблицу и входить/выходить из системы; ADMIN может добавлять, редактировать и удалять записи. Используется Spring Security.

Откройте проект, созданный на занятии 7 — вся дальнейшая работа ведётся в нём же.
Часть 1. Подключение Spring Security
Задание 1.1. Зависимость

Добавьте в pom.xml:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

Перезапустите приложение и откройте http://localhost:8080/items — Spring Security автоматически включит форму входа со сгенерированным паролем в консоли. Это ожидаемо: далее вы настроите собственную конфигурацию.
Задание 1.2. Сущность User и роли

Создайте пакет mpt.it.app.security и в нём:

package mpt.it.app.security;

public enum Role {
    USER, ADMIN
}

package mpt.it.app.security;

import jakarta.persistence.*;

@Entity
@Table(name = "app_users")
public class AppUser {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    private Role role;

    public AppUser() {}

    public AppUser(String email, String password, Role role) {
        this.email = email;
        this.password = password;
        this.role = role;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
    public Role getRole() { return role; }
    public void setRole(Role role) { this.role = role; }
}

package mpt.it.app.security;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface AppUserRepository extends JpaRepository<AppUser, Long> {
    Optional<AppUser> findByEmail(String email);
}

Часть 2. Аутентификация
Задание 2.1. UserDetailsService

package mpt.it.app.security;

import org.springframework.security.core.userdetails.*;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.stereotype.Service;

@Service
public class AppUserDetailsService implements UserDetailsService {

    private final AppUserRepository repository;

    public AppUserDetailsService(AppUserRepository repository) {
        this.repository = repository;
    }

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        AppUser user = repository.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException("Пользователь не найден"));

        return org.springframework.security.core.userdetails.User
            .withUsername(user.getEmail())
            .password(user.getPassword())
            .authorities(new SimpleGrantedAuthority("ROLE_" + user.getRole().name()))
            .build();
    }
}

Задание 2.2. Конфигурация безопасности

package mpt.it.app.security;

import org.springframework.context.annotation.*;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/register").permitAll()
                .requestMatchers("/items/save", "/items/delete/**", "/items/edit/**").hasRole("ADMIN")
                .requestMatchers("/items").authenticated()
                .anyRequest().permitAll()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/items", true)
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            )
            .csrf(AbstractHttpConfigurer::disable);

        return http.build();
    }
}

Обратите внимание: маршруты изменения данных (/items/save, /items/delete/**, /items/edit/**) доступны только роли ADMIN; сам просмотр списка (/items) — любому аутентифицированному пользователю.
Часть 3. Регистрация и страницы входа
Задание 3.1. Контроллер регистрации

package mpt.it.app.security;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
public class AuthController {

    private final AppUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public AuthController(AppUserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @GetMapping("/login")
    public String loginPage() { return "login"; }

    @GetMapping("/register")
    public String registerForm(Model model) {
        model.addAttribute("user", new AppUser());
        return "register";
    }

    @PostMapping("/register")
    public String register(@ModelAttribute AppUser user) {
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        user.setRole(Role.USER); // по умолчанию новый пользователь — USER
        userRepository.save(user);
        return "redirect:/login?registered";
    }
}

Задание 3.2. Шаблоны login.html и register.html

Создайте src/main/resources/templates/login.html:

<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head><meta charset="UTF-8"><title>Вход</title>
<link rel="stylesheet" th:href="@{/css/style.css}"></head>
<body>
<h2>Вход в систему</h2>
<form th:action="@{/login}" method="post">
    <input type="email" name="username" placeholder="Email" required/>
    <input type="password" name="password" placeholder="Пароль" required/>
    <button type="submit">Войти</button>
</form>
<p><a th:href="@{/register}">Регистрация</a></p>
</body>
</html>

Создайте src/main/resources/templates/register.html с формой регистрации (email, пароль), похожей по стилю на login.html, использующей th:object="${user}" и th:field="*{email}" / th:field="*{password}".
Задание 3.3. Ссылка выхода в items.html

Добавьте в items.html (в шапку страницы):

<form th:action="@{/logout}" method="post">
    <button type="submit">Выйти</button>
</form>

Часть 4. Скрытие элементов управления по роли
Задание 4.1. Подключение Thymeleaf Security Dialect

Добавьте зависимость:

<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity6</artifactId>
</dependency>

В items.html добавьте пространство имён:

<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">

Задание 4.2. Скрытие формы и кнопок для USER

Оберните форму добавления/редактирования и кнопки «Редактировать»/«Удалить» атрибутом:

<div sec:authorize="hasRole('ADMIN')">
    <!-- форма добавления и кнопки редактирования/удаления -->
</div>

Теперь пользователь с ролью USER видит только таблицу и не видит элементов управления, даже если попытается обратиться к защищённому маршруту напрямую (это дополнительно блокируется на уровне SecurityConfig).
Часть 5. Начальные данные и проверка
Задание 5.1. Создание тестовых пользователей при старте

package mpt.it.app.security;

import jakarta.annotation.PostConstruct;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;

@Component
public class SecurityInitializer {

    private final AppUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public SecurityInitializer(AppUserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @PostConstruct
    public void init() {
        if (userRepository.count() == 0) {
            userRepository.save(new AppUser("user@test.com", passwordEncoder.encode("user123"), Role.USER));
            userRepository.save(new AppUser("admin@test.com", passwordEncoder.encode("admin123"), Role.ADMIN));
            System.out.println("Созданы тестовые пользователи: user@test.com / admin@test.com");
        }
    }
}

Задание 5.2. Проверка ролей

Запустите приложение и проверьте:

    Войдите как user@test.com / user123. Убедитесь, что вы видите таблицу, но не видите форму добавления и кнопки редактирования/удаления.
    Войдите как admin@test.com / admin123. Убедитесь, что можете добавлять, редактировать и удалять записи.
    Попробуйте открыть /items/delete/1 под учёткой USER напрямую через адресную строку — что происходит?
    Зарегистрируйте нового пользователя через /register — с какой ролью он создаётся по умолчанию?
    Выйдите из системы через кнопку «Выйти» — что происходит с доступом к /items?

Контрольные вопросы

    Чем отличается hasRole("ADMIN") от hasAuthority("ROLE_ADMIN")?
    Зачем нужен PasswordEncoder? Что случится, если сохранить пароль в базе без шифрования?
    Что делает UserDetailsService и когда Spring Security его вызывает?
    В чём разница между ограничением доступа в SecurityConfig (через requestMatchers) и скрытием элемента в шаблоне через sec:authorize? Почему нужны оба?
    Что произойдёт при попытке ADMIN-маршрута пользователем с ролью USER, если он введёт URL вручную?
    Почему в SecurityInitializer пароли шифруются перед сохранением, а не хранятся как есть?

Что сдать по итогам занятия

    Проект с занятия 7, дополненный: регистрацией, страницей входа, ролями USER/ADMIN;
    USER может только просматривать и входить/выходить, ADMIN может редактировать таблицу;
    элементы управления скрыты для USER в интерфейсе и заблокированы на уровне маршрутов;
    ответы на контрольные вопросы.

Итог: к концу занятия 8 у вас есть полноценное индивидуальное веб-приложение — CRUD на вашу тему + аутентификация и разграничение доступа.


Лекция 7 — кратко:
Spring берёт на себя создание объектов и их связывание (IoC/DI). 
Spring Boot добавляет автонастройку и встроенный сервер — приложение запускается через main() без XML. 
Слои: Controller (принимает запрос) → Service (бизнес-логика) → Repository (доступ к БД через JpaRepository). 
Thymeleaf связывает HTML с данными (th:each, th:field). 
Spring Security разграничивает доступ по ролям (USER/ADMIN).

Практика 7: 
Каждый создаёт свой CRUD-проект (своя тема из списка 27) — Entity + Repository + Service + Controller + Thymeleaf-страница + собственный CSS.

Практика 8: 
В этом же проекте добавляются регистрация, вход и роли — USER только просматривает, ADMIN редактирует.










Краткое объяснение примеров user 1–4 
|Пример|	Что показывает|
|---|---|
|user 1|	Простейший пример: @RestController возвращает обычный текст напрямую (“Hello Ali”) без HTML-страницы — разница между @RestController и @Controller.|
|user 2	|Используется @Controller + Thymeleaf: метод возвращает имя HTML-файла (helllllllloooooo aliiiiiiiii.html) из папки templates, а не текст напрямую. Обратите внимание: имя класса hellocontroller начинается со строчной буквы, что нарушает соглашение об именовании классов в Java (имя класса должно начинаться с заглавной буквы).|
|user 3|	Добавляется настоящий Thymeleaf: динамические данные передаются через Model (текущий день недели) и отображаются на странице через th:text="${today}" — первый пример связи данных с сервера со страницей.|
|user 4	|Самый полный пример: база данных H2 + Hibernate целиком — Student (Entity) → StudentRepository (JpaRepository) → StudentService (бизнес-логика) → StudentController (отображает таблицу студентов) + AppInit, который автоматически заполняет данные при старте через @PostConstruct. Этот пример полностью повторяет архитектуру практического занятия 7 (Entity→Repository→Service→Controller→Thymeleaf).|












Роли в проекте Security 
Учётные данные тестовых пользователей
Созданы автоматически при старте приложения в config/AppInitializer.java.

|Роль |	Email  (логин) |	Пароль|
|---|---|---|
|SUPER_ADMIN	| superadmin@example.com |	password|
|ADMIN	| admin@example.com | 	password|
|USER | 	user@example.com |	password|

Права доступа по ролям
Настроены в config/SecurityConfig.java и аннотациях @PreAuthorize в контроллерах.

|Роль|	Доступ|
|---|---|
|USER|	Только просмотр /api/students|
|ADMIN|	Просмотр + изменение студентов /api/students/**|

SUPER_ADMIN	Всё, что ADMIN, + управление пользователями /users и /api/users (просмотр, смена ролей, удаление) — UserWebController.java и UserRestController.java
Коротко
USER — только смотрит; ADMIN — смотрит и управляет студентами; SUPER_ADMIN — управляет ещё и самими пользователями (назначает роли, удаляет учётные записи).


Должно быть на http://localhost:8080/

Сайт по string — https://start.spring.io/




