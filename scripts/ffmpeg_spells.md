ffmpeg: 

**MP4 (na LinkedIn, ostry i lekki):**

ffmpeg -framerate 24 -i flip\_m01.%04d.jpg -c:v libx264 -pix\_fmt yuv420p -crf 18 m01\_bryla.mp4



*# %04d to numer klatki z czterema cyframi, czyli to samo co $F4 w Houdinim.*

*# -crf 18 oznacza wysoką jakość (mniejsza liczba to lepsza jakość i większy plik).*



**GIF (do README, wiadomości, portfolio):**



ffmpeg -framerate 24 -i flip\_m01.%04d.jpg -vf "fps=12,scale=800:-1:flags=lanczos,split\[a]\[b];\[a]palettegen\[p];\[b]\[p]paletteuse" m01\_bryla.gif



*# W GIF-ie: fps=12 zmniejsza rozmiar pliku, scale=800 ustawia szerokość, a palettegen/paletteuse dobiera paletę kolorów do Twojego obrazu, więc nie ma brzydkich pasów.*

