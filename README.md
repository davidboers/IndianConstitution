This is an independent project creating a dynamic and interactive digital copy of the Constitution of India.

# Resources

- [link](https://www.legislative.gov.in/documents/constitution-of-india/constitution-of-india-AjN2EjMtQWa?pageTitle=Constitution-of-India): Indian government's repository containing the English-language version as well as translations into various languages. A diglot Hindi-English version is also provided.
- [link](<https://www.legislative.gov.in/documents/constitution-of-india/the-constitution-amendment-acts-YTM2EjMtQWa?pageTitle=The-Constitution-(Amendment)-Acts>): Constitution Amendment Acts.
- [link](https://en.wikipedia.org/wiki/List_of_amendments_of_the_Constitution_of_India): Wikipedia's overview of all 106 constitutional amendments.
- [link](https://web.archive.org/web/20131203013122/http://164.100.47.134/intranet/CAI/2.pdf): An (outdated) list of constitutional amendments with detailed effective/notification dates, and ratifying states.
- [link](https://www.loc.gov/resource/llscd.57026883/): Photocopies of the original handwritten constitution in English by the Library of Congress (United States).
- [link](https://upload.wikimedia.org/wikipedia/commons/9/9f/Amendments_to_the_Constitution_of_India.pdf): This is a list of all constitution amendment acts up to the 103rd amendment, and many of the other acts that amend the constitution.
- [link](https://www.legislative.gov.in/static/uploads/2025/06/d26a074aded05b773e0cd05f75b489e1.pdf): List of Constitution Orders.
- With regard to acts of Parliament that amend the constitution other than Constitution Amendment acts (there is a distinction), you can use [India Code](https://indiacode.gov.in/home) to find the text of the acts. Additional resources for specific acts include:
    - [link](https://www.legitquest.com/act/constitution-amendment-of-the-first-and-fourth-schedules-order-1950/10023): Constitution (Amendment of the First and Fourth Schedules) Order, 1950.
    - [link](https://prsindia.org/files/bills_acts/acts_states/goa/1987/1987GOA18.pdf): Goa, Daman and Diu Reorganisation Act, 1987.
    - [link](https://khadc.nic.in/acts_rules_regulations_bills/misc/NOTIFICATION%20NO%20DCA%2031-72-11%20dated%2014.6.73.pdf): Government of Meghalaya Notification No. DCA 31/72/11.
    - [link](<https://prsindia.org/files/bills_acts/bills_parliament/2026/Kerala_(Alteration_of_Name)_Bill_2026.pdf>): Kerala (Alteration of Name) Act, 2026.
    - [link](https://indiankanoon.org/doc/127846701/): Madras State (Alteration of Name) Act, 1968.
    - [link](<https://mizoramassembly.in/storage/Assembly/Gazette/GN/GZGN1ISS_008(I).pdf>): Mizoram District Councils (Miscellaneous provisions) Order, 1972. (page 19 of the .pdf)
    - [link](https://indiankanoon.org/doc/45260278/): Mysore State (Alteration of Name) Act, 1973.
    - [link](https://indiankanoon.org/doc/994864/): State of Arunachal Pradesh Act, 1986.
    - [link](https://indiankanoon.org/doc/104006180/): State of Mizoram Act, 1986.

# How to serve locally

## Using Docker

Serve locally with Docker:

```bash
$ docker build -t indianconstitution .
$ docker run --rm -it -p 4000:4000 indianconstitution
```

Tested on Docker version 28.4.0. You can use this method to preview any changes.

## Using Gemfile

```bash
$ bundle install
$ bundle exec jekyll serve
```

Tested on Bundle version 4.0.20.

# Todo

## Quality and usability

- Effective dates
- Italics in TOC (article 64)
- Timelines

## Features

- Table of constitution orders
- Links to interpretation articles

## Dev

- Contributing
