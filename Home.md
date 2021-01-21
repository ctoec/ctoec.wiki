
Last updated January 14, 2021 by Amelia Wellers 

# Introduction  

The following wiki outlines the OEC Website’s goals, main user groups, technology and features.  

## Website Goals 
The OEC Website is OEC’s face to the world. It serves as OEC’s home base for providing resources for families, providers, and advocates to help them achieve their goals. The website is designed to be widely accessible, easy to use and navigate, and fully mobile responsive.  

### Users and Their Goals 
The website was built using a human-centered design approach. Research and usability testing was performed in 2019 to better understand and build around the needs of OEC’s website users. 

|Users|Goals|
|-----|-----|
|OEC Staff|Easily update information and resources on the website to communicate effectively.|
|Providers / Professionals|Find information about licensing, background checks, regulations and requirements, professional development, forms and docs, and funding.| 
|Families|Explore or find services, get help paying for child care, learn about child development, and file a complaint.|
|Advocates| Get information about OEC’s programs, legislation, research, reports, contracts, and performance metrics. |

## Content Strategy

All content is written using plain language in order to ensure that content is easy to read, understand and use. The main navigation of the website has been designed to shorten the path from the first interaction to the last interaction for each of the four user groups based on their goals. 

## Technology and Design 

### Content Management System (CMS) 

The OEC Website is built using the WordPress CMS. Wordpress is a modern, widely used content management system that is open source and well-supported. It has a large variety of features and plug-ins that make it flexible to meet OEC’s needs over time. Wordpress is also the same platform used by other websites that OEC manages (e.g. B23, C4K, Thrive). 

### Theme

Benjamin is a flexible and feature-rich WordPess theme built according to USWDS‘s Design Principles and housed on ctoec.org’s github repository. The site also uses a companion plugin called Franklin. This theme is Section 508 accessibility compliant by design. 

### Gutenberg Editor 
Wordpress’s default editor is Gutenberg built by the WordPress core development team. This allows non-developers to engage in flexible content creation using a default library of content blocks. Block Lab has also been included for building custom blocks.   

### Plugins 
The website uses a variety of additional plugins to assist with content and security maintenance. All plugins have been vetted to ensure that the website remains accessible and easy to use across all devices. 

## Environments  

### Stage 
The staging site can be found at Stage.ctoec.org, and serves as a training sandbox for all OEC Staff or development teams to test out new content, designs, or plugins without the risk of changing live content. The staging site includes the Hide my WP plugin, which restricts access to anyone who does not have login credentials.   

### Live 
Ctoec.org is the live site that is accessible to the public.  

### Maintenance 
The ctoec.org website is not set up with a traditional dev -> stage -> production migration flow.  For this reason, the stage site can become out of date compared to the live site very quickly. It is advised to first replicate the live environment and copy it into the staging environment entirely before testing feature updates. This will ensure that nothing unexpected occurs when adding larger changes to the live site.  

## Features  
Below are the additional features that have been added to ctoec.org to meet the needs and of OEC’s users.  

### Language Translation  
The website uses Google Translate to translate each page of the website into six different languages: Spanish, Chinese, Vietnamese, Portuguese, Arabic, and Haitian Creole.  

### Calendar  
The website uses a plugin called Timely, that provides multiple options for event calendar management.  

### Forms 
The website uses a plugin called Gravity Forms to provide flexible form-builder for a variety of form needs.   

### Campaign Monitor API integration 
Campaign Monitor is the email marketing platform preferred by the CT Department of Administrative Services. Currently, an API integration with WordPress allows form submissions to directly populate an email subscription list, bypassing WordPress entirely. 

### Yoast SEO 
The Yoast SEO plugin allows page editors to modify the Google preview, keyphrases, and  analyze the readability of content for each page to improve search results.  