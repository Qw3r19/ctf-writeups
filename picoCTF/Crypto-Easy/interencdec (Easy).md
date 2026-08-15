### https://learn.cylabacademy.org/library/418?page=1&category=2

1. скачиваю файл enc_flag.
2.  в системе линуха перемещаюсь в директорию загрузок
3. читаю содержимое командой cat
	1. debian@DESKTOP-T43SEAA:/mnt/c/Users/Alena/Downloads$ cat enc_flag	<mark style="background: #FFF3A3A6;">YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclgyMHdNakV5TnpVNGZRPT0nCg==</mark>
4. в CyberChef вставляю прочитанную строку расшифровываем из base64 (CyberChef подсказывает).
	1. получаю строку
		b'd3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX20wMjEyNzU4fQ== '
	2. начало выглядит лишним (символ b) - пробую удалить и посмотреть ещё раз.
		wpjvJAM{jhlzhy_k3jy9wa3k_m0212758}
			расшифровываю ещё раз из base64 (опять подсказывает).
5.  получаю строку wpjvJAM{jhlzhy_k3jy9wa3k_m0212758}. понимаю что похоже на шифр цезаря.
		расшифровываю с помощью сайта https://planetcalc.ru/1434/. и просматриваю строки на встречаемость picoctf{..}  --> тут встречается на 19 роторе.
		![[Pasted image 20260714105347.png]]

Получаю наш флажок <mark style="background: #FF5582A6;">picoCTF{caesar_d3cr9pt3d_f0212758}</mark>














































![[Base/enc_flag]]