**Website**: [Vrouwen eredivisie](https://vrouweneredivisie.nl/)

## Lighthouse test
Accesibility: 92

### Found errors: 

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

Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users

A way to make links more accessible:


`<h4>Neighborhood News</h4>`

 `<p>Seminole tax hike: Seminole city managers are proposing a 75% increase in `

 `property taxes for the coming fiscal year.`

 `<a href="taxhike.html" aria-label="Read more about Seminole tax hike">[Read more...]</a>`

 `</p> `

 `<p>Baby Mayor: Seminole voters elect the city's youngest mayor ever by voting in 3 year`

 `old Willy "Dusty" Williams in yesterday's mayoral election.`

 `<a href="babymayor.html" aria-label="Read more about Seminole's new baby mayor">[Read more...]</a>`

 `</p>`




***

### Passed audits

![image](https://github.com/user-attachments/assets/99395125-7e7b-4e52-beab-059ef59d572a)

_Informative elements should aim for short, descriptive alternate text. Decorative elements can be ignored with an empty alt attribute_.

![image](https://github.com/user-attachments/assets/b0068430-8d02-43f3-9950-f61c00ca2617)

_Low-contrast text is difficult or impossible for many users to read_


## Manual tests

### Keyboard navigation
The website’s interactive elements are generally navigable using the keyboard, but some focus indicators could be more visible for better accessibility.

fix: 
Ensure all interactive elements are keyboard accessible. Add a visible focus indicator (e.g., a border or background color change) for each navigable element.

Use `:focus` pseudo-classes in CSS to make the focus state more prominent.

### Screen reader

There's no clear evidence of ARIA labels for dynamic elements like buttons and menus, which might hinder screen reader effectiveness. Images also seem to lack proper alt text.

fix:
Assign ARIA landmarks for complex interactions (e.g., forms, carousels) to make them more accessible

For more info on ARIA landmarks and accessibility click [here](https://github.com/Tindyy/we-love-web-notes/wiki/Fenna-de-Wilde#2-aria-attributes)

### Colour contrast

The color contrast is overall very good however in some parts of the website it could use improvement. for example in the image below, this could be a hinder for people who struggle with color blindness and vision problems

![image](https://github.com/user-attachments/assets/cc1dfc95-bff1-4d02-a52a-e127b9066a4d)

