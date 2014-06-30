Обычный reveal modal в foundation растягивается на 80% экрана. Для того, чтобы ограничить его ширину были добавлены два специальных класса `reveal-modal-alt` и `reveal-modal-inner`. Первый стоит добавить к обертке модала рядом с `reveal-modal`, а контент модала обернуть во враппер со вторым:

```html
<div id="myModalAlt" class="reveal-modal reveal-modal-alt" data-reveal>
	<div class="reveal-modal-inner">
		<h2>Awesome. I have it.</h2>
		<p class="lead">Your couch.  It is mine.</p>
		<p>Im a cool paragraph that lives inside of an even cooler modal. Wins</p>
		<a class="close-reveal-modal">&#215;</a>
	</div>
</div>
```

За максимальную ширину такого попапа отвечает переменная `$reveal-fixed-width` в `_settings_common.scss`, по умолчанию она равна `$row-width + rem-calc(200)`.

Для попапов другой ширины можно добавить на внутренний враппер еще какой-то класс с отличным `max-width`, или задать инлайном, если вам позволяет религия так делать.