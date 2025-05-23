# Komandos nariai:
Tomas Bacevičius,
Emilija Ačaitė,
Liutauras Pavilionis,
Tomas Šibirkštis

# Projekto aprašymas
DuTomai – tai 2D šaudyklė su vaizdu iš viršaus, skirta vienam žaidėjui. Žaidimo tikslas yra pereiti visus esančius lygius. Šis žaidimas skirtas Windows operacinėms sistemoms.

# Techninis aprašymas
Žaidimas kurtas naudojant atvirojo kodo žaidimų kūrimo variklį "Unity". Projekto valdymui bei komandos darbui naudota "Jira", bendravimui "Discord" ir "Messenger" platformas.

# Testavimas ir rezultatai



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tomas/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tomas/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding:0px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Funkcijos   demonstravimas | Hipotezė | Rezultatas
-- | -- | --
![image](https://github.com/user-attachments/assets/af10293e-db2a-4b32-9c9d-18c1ffd2e4af)|"Play" mygtukas turi atidaryti lygio pasirinkimo langą|![image](https://github.com/user-attachments/assets/9b0a9f05-e3b2-44a8-aa24-3db2ce154e7f)
![image](https://github.com/user-attachments/assets/9895cf77-cbb0-4d7c-95c0-dcd20908449e)|"Options" mygtukas turi atidaryti nustatymų langą|![image](https://github.com/user-attachments/assets/7dea830b-a60c-4c9e-b9be-a02d6f59ce36)
![image](https://github.com/user-attachments/assets/06e3ace9-6653-4a4a-8c57-2f362a9ce7ca)|"Options" lange slapyvardžio keitimas keičia pagrindiniame lange žaidėjo slapyvardį|![image](https://github.com/user-attachments/assets/8147e483-ecc1-45e5-8714-cbf3db58a075)
![image](https://github.com/user-attachments/assets/c3476bbe-674d-4c2f-a894-4b08c8abcbbd)|Mygtukas "Quit" turi išjungti pilnai išjungti žaidimą|Žaidimas išjungtas
![image](https://github.com/user-attachments/assets/62dfdc05-e303-4e45-b92a-9caabcb28627)|"Characters" mygtukas turi atidaryti personažo pasirinkimo langą|![image](https://github.com/user-attachments/assets/c49b954a-5c38-4645-b556-3df02e8b8aac)
![image](https://github.com/user-attachments/assets/0781a613-0d5a-4cee-ab16-32d119ecf489)|"Upgrades" mygtukas turi atidaryti patobulinimų pirkimo langą|![image](https://github.com/user-attachments/assets/77f13736-a9a6-4804-a784-a2991c5ea296)
![image](https://github.com/user-attachments/assets/6e74b954-1ceb-4b57-b2be-114b259671de)|"Upgrades" lange, mygtukai, kurie pakelia lygi tam tikro patobulinimo, turi veikti ir išsaugoti informacija|![image](https://github.com/user-attachments/assets/dc145f31-6694-4a2b-8b12-2450ec19a82f) Matomas gyvybių lygio pakėlimas iš antro lygio į trečią lygį
![image](https://github.com/user-attachments/assets/dd57d2de-0774-4c30-8360-16da0f6b22d7)|Pauzės meniu mygtukas "Home" turi grąžinti vartotoją į pagrindinio menių langą|![image](https://github.com/user-attachments/assets/4f0c636d-e391-4a02-867a-c44273345657)
![image](https://github.com/user-attachments/assets/4a54f56f-a7cb-4438-87f6-fa9a088e3d75)|Pauzės meniu mygtukas "Home" turi išjungti pauzės meniu ir leisti tęsti žaidimą|![image](https://github.com/user-attachments/assets/5e33bd53-b54c-4e06-bfcb-86fd8a8cf485) Išjungiama pauzės meniu ir tęsiamas žaidimas
![image](https://github.com/user-attachments/assets/b9f5f917-429e-4f98-99e1-d534b69c9d74)|Pauzės meniu mygtukas "Restart" turi išjungti pauzės meniu ir paleisti lygį iš naujo|![image](https://github.com/user-attachments/assets/828f9ec5-6f7f-44b5-84d9-b0df47c21591) Pauzės meniu išjungtas ir paleistas lygis iš naujo
![image](https://github.com/user-attachments/assets/99c5e795-6018-4fcc-9ce9-bdf8ac7a53f2)|Gyvybių rodiklis turi mažėti gavus žalą nuo priešų|![image](https://github.com/user-attachments/assets/9326f354-0f32-4a22-b895-8cd365016d4c) Gyvybių rodiklis veikia korektiškai
![image](https://github.com/user-attachments/assets/f0239425-b919-40f4-a47f-9cce6aa17fe4)|Priešo gyvybių rodiklis turi mažėti gavus žalą nuo žaidėjo|![image](https://github.com/user-attachments/assets/ab5a9ee5-96b6-47e3-90ee-23cf37042402) Priešo gyvbių rodiklis veikia korektiškai
</body>

</html>

# Naudotojo dokumentacija
Naudotojas, įjungęs žaidimą, iškart patenka į pagrindinį meniu, kuriame gali pasirinkti šiuos langus: „Play“, „Options“, „Characters“, „Upgrades“ arba išeiti iš žaidimo paspausdamas mygtuką „Quit“. Paspaudęs „Play“, naudotojas patenka į lygio pasirinkimo langą, kuriame gali pasirinkti norimą lygį.

Lange „Options“ galima nustatyti įvairias žaidimo parinktis. Lange „Characters“ naudotojas gali pasirinkti pagrindinį veikėją. Lange „Upgrades“ galima pagerinti tam tikrų patobulinimų lygį.

Žaidimo lygiuose naudotojas gali atidaryti pauzės meniu, kuriame yra galimybė: tęsti žaidimą, pradėti iš naujo arba išeiti iš žaidimo.



