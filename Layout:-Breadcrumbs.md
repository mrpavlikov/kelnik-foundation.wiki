Foundation предоставляет разметку [хлебных крошек](http://foundation.zurb.com/docs/components/breadcrumbs.html), однако ее неплохо бы дополнить [микроразметкой](https://support.google.com/webmasters/answer/185417?hl=en ), которую понимает и выводит Google. Если сложить и то и другое, получится примерно так:

```html
<ul class="breadcrumbs">
    <li itemscope itemtype="http://data-vocabulary.org/Breadcrumb">
        <a itemprop="url" href=""><span itemprop="title">Главная</span></a>
    </li>
    <li itemscope itemtype="http://data-vocabulary.org/Breadcrumb">
        <a itemprop="url" href="remont/"><span itemprop="title">Ремонт</span></a>
    </li>
    <li itemscope itemtype="http://data-vocabulary.org/Breadcrumb" class="current">
        <a itemprop="url" href="remont/iphone/"><span itemprop="title">Ремонт iPhone</span></a>
    </li>    
</ul>
```

Помимо аттрибутов обращаем внимание на добавивщийя тег `<span>`, а так же на класс `current` на последней крошке. Если все оставить как есть, “текущая” последняя крошка будет того же цвета, что и ссылка. Фикс:

```scss
.breadcrumbs > *.current span {
        color: $crumb-font-color-current;
}
```
