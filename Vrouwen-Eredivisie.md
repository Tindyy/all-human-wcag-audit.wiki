**Website**: [Vrouwen eredivisie](https://vrouweneredivisie.nl/)

## Lighthouse test
Accesibility: 92

Found errors: 

Document doesn't have a `<title>` element

![image](https://github.com/user-attachments/assets/65aad923-9b0f-46bf-9c96-8da212ee3cf7)

Why add a <title> element? 

Because screen readers use document titles to give an overview of the page. Search engines also rely on document titles.
U can fix this by adding a title in the head:

`<head>`

    `<meta charset="UTF-8">`

    `<meta name="viewport" content="width=device-width, initial-scale=1.0">`

    `<title>Azerion vrouwen eredivisie</title>`

    `<link rel="stylesheet" href="styles.css">`

`</head>`


Links do not have a discernible name

![image](https://github.com/user-attachments/assets/0948e901-1506-4b45-af20-cedd07de2cbc)


***

passed audits

![image](https://github.com/user-attachments/assets/99395125-7e7b-4e52-beab-059ef59d572a)

![image](https://github.com/user-attachments/assets/b0068430-8d02-43f3-9950-f61c00ca2617)

