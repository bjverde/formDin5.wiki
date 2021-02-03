o FormDin 5 é um adaptador sobre o Adianti 7.x portando nem tudo do FormDin4 vai funcionar no FormDin5 especialmente o que diz respeito a Layout. O FormDin5 tem o foco em responsividade, o FormDin 4 foi criado em uma época que não existiam smartphones tudo era feito para o computador.

# Form
Ao criar um novo existem várias diferenças, 

FormDin4
```php
$frm = new TForm('Campos com campo Ajuda e campo BoxField', $strHeight, $strWidth);
```

FormDin5
```php
$frm = new TFormDin($this,'Campos com campo Ajuda e campo BoxField');
```