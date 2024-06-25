In the vast, interconnected realm of the internet, security threats are as diverse and complex as the web itself. One such threat, often overlooked yet potentially devastating, is tabnabbing. This blog, tabnabbing attacks, aims to illuminate the obscure corners of this cybersecurity threat, detailing its mechanics, manifestations, and, most importantly, preventive measures. Let’s embark on this knowledge journey and arm ourselves against the menace of tabnabbing.

# **Illuminating the Shadow: Understanding Tabnabbing**

In the simplest of terms, tabnabbing is a cyber-attack method where a malicious website redirects a legitimate page to an infamous one, often without the user’s knowledge. This sly technique can be a potent tool in phishing attacks, making it a significant security concern.

## **The Loophole: Same-Origin Policy**

To comprehend the root of tabnabbing, one must understand the same-origin policy. This policy is a crucial security mechanism that isolates different websites from each other, ensuring, for instance, that google.com cannot access your Facebook feed even though both tabs are open in the same browser.
However, the same-origin policy is not infallible. It has certain “holes” that allow websites to interact with each other to a limited extent. The most relevant loophole for tabnabbing is as follows:

> * When websites A and B belong to different origins,

> * Website A acquires a window handle for website B,

> * Then, website A can redirect website B’s window to any URL at anytime.

> * This loophole fuels the very existence of tabnabbing attacks.

## **Anatomy of a Tabnabbing Attack**

There are several ways a rogue website could gain control of your website’s window handle. Here are the most common:

**1. Reverse Tabnabbing by the Good Site Opening a Window**

The reverse scenario is also possible: your website opens a malicious site via window.open, and the rogue site gains a window handle to your site via the window.opener property.

`window.open('https://evil.example'); // On the malicious site... window.opener.location.replace('https://hacked.example');`

**2. Reverse Tabnabbing via Links**

If your website links to a malicious site with a target=”_blank”, allowing the linked site to open in a new tab/window, the linked site can refer to your site via window.opener.

window.opener.location.replace(‘https://hacked.example’);

**3. Reverse Tabnabbing via Frames**

If your website loads another site in an IFRAME, the rogue site in the frame can gain a window handle to your site using the window.parent property.

`window.parent.location.replace('https://hacked.example');`

Example 1: Redirecting the original website using Tabnabbing. 

In order to demonstrate this example, let’s follow the steps given below – 

1) Open a text editor and enter the following code.

`<html> `

`<body> `

`<button onclick=" window.open('https://bad.example.com')">Vulnerable target using javascript to open the new page</button> `

`</body> `

`</html>`  

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/5509815b-c514-4189-8d66-8d1043daaf8b)

2) Select the format as “All types(*,*)” and save this file as example.html.  

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/00b4e5e8-f57b-44d1-94e8-26e7c32aaa74)

3) Now, execute the example.html file, and you’ll observe that the page loads in the default web browser, presenting a button that directs users to a target website. While it may appear as a simple webpage with a button, consider a scenario where you’re testing an e-commerce web application featuring a “Print receipt” button that redirects users to another website using the JavaScript property window.open or the HTML property about_blank for printing receipts. In such a case, the original website could be vulnerable to exploitation through a technique known as Tabnabbing.

4) Upon inspecting the button mentioned above, you’ll notice that it employs the window.open JavaScript property to guide users to an external website. (To access the inspect function, right-click on the webpage and choose “inspect.”)

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/47949d11-edfc-491b-b9f1-cc610121fa12)

5) Next, close the inspector and click on the following button.

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/1c1e5c32-a7ba-4603-8d5a-bb6a4112aba7)

6) Upon clicking the button, notice that the webpage leads the user to another website.   

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/1b39472f-0241-4065-bc37-e20cb6e4e5cf)

7)Once this webpage is loaded right, click on it, click on “Inspect,” and open the console tab. 

8) In the “Console” Tab, type the following command

`window.opener.location=" http://bing.com/" and press the "Enter" key.`

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/c0725f99-481e-44c2-8162-413c7df99e3d)

9) Notice that the original window gets redirected to the target website mentioned in the window.opener.location property.  

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/df12bdae-4a30-4b71-85b6-2f2b4a4964be)

![image](https://github.com/Redfox-Secuirty/Deciphering-the-Threat-of-Tabnabbing-Attacks/assets/173128884/c6b233ae-7ce7-49c5-bf13-a9715c12689d)

### **Fortifying Your Defenses: Preventing Tabnabbing Attacks**

Fortunately, you can adopt several measures to safeguard your web application from tabnabbing attacks:

**1. Implement a Cross-Origin Opener Policy**

The Cross-Origin Opener Policy (COOP), a relatively recent browser security feature, can help prevent tabnabbing attacks. By returning a specific HTTP response header from your web server, browsers that support COOP will process-isolate your document, rendering potential attackers incapable of accessing your window.

`Cross-Origin-Opener-Policy: same-origin`

**2. Set the rel=”noopener” Attribute to Your Links**

To prevent tabnabbing via links, include the rel=”noopener” attribute in the a-tag of your links.

`<a href="https://www.example.com" rel="noopener noreferrer">Link Text</a>`

**3. Sandbox Your Frames**

To prevent tabnabbing attacks from websites loaded in an iframe, sandbox the frame using the sandbox attribute.

`<iframe sandbox="allow-scripts allow-same-origin" src="https://www.example.com"></iframe>`

**4. Implement an Isolation Policy with Fetch Metadata**

Implementing an isolation policy with fetch metadata allows you to block HTTP requests on the server side if they originate from unwanted websites or occur in suspicious contexts.

### **TL;DR**

Tabnabbing attacks, while often overlooked, can pose a significant threat, particularly when used as part of targeted phishing attacks. However, by understanding the mechanics of these attacks and implementing the preventive measures detailed above, you can effectively safeguard your web applications and users. As developers, it’s our responsibility to ensure the security of our applications, no matter how cunning the threats may be.

[Redfox Security ](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [Contact us](https://redfoxsec.com/contact-us-2/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems, and provide recommendations to remediate them.](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [Courses](https://academy.redfoxsec.com/).


