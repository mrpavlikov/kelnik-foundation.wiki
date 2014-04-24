На каждом сайте теперь встречается логотип Кельника, где при наведении меняется текст. Каких только вариантов обработки этого нет. Вот, например, Marvel:

```
/* KS LOGO */
var ks = $('#ks'),
	ks_link = ks.find('a');
	ks_txt = ks_link.find('span').text(),
	ks_txt_ttl = ks_link.attr('title');
ks.hover(function(){
	ks_link.find('span').text(ks_txt_ttl);
}, function(){
	ks_link.find('span').text(ks_txt);
})
/* END KS LOGO */
```

Распространенная практика засорить переменными scope, написать много ненужного кода и т.д. Title - тоже не лучший аттрибут для таких манипуляций. Вот пример, как стоит делать этот логотип с грядущего сайта Кардана:

Разметка:

```
<a href="http://kelnik.ru" target="_blank" id="ks" class="ks" data-hover-text="для тех, кто едет">
	Сделано <br><span>в Кельнике</span>
</a>
```

Код:

```
(function logoTextToggle(logo) {
	var logoText = logo.find('span');
	var list = [logoText.text(), logo.data('hover-text')];
	var i = 0;

	logo.on('mouseenter mouseleave', function changeText() {
		i = ++i & 1;
		logoText.text(list[i]);				
	});
})($('#ks'));
```

Как нетрудно видеть, тут нет ни копипасты, ни лишнего поиска по DOM, ни засорения scope, все в одном closure с вполне понятным названием, так что даже и комментарии можно упразднить.

Дополнительный бонус - это лучше жмется uglifier'ом.