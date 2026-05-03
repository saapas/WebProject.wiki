# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



Toni Makkonen

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---


There should be some restriction on the deployed API usage, since right now everyone can DELETE and POST anything on to the NGROK server. Some sort of key or admin privileges should be implemented on the main API, so only the owners can use these commands, but we didn't focus mainly on that. I would also probably improve the discord bot to a more intuitive client, with e.g. using buttons and being able to navigate through clicking and not only commands. Also a bit more could probably be done on the visual side event though the options are limited due to the nature of the client.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

Now knowing what we know, I would definitely prepare a more planned structure for the project as a whole. I would separate the API, stat service and client more cleanly from the start, and in general define the API more carefully to avoid unnecessary hassle of e.g. moving/renaming folders. I would also design some security features to make the process more secure. I think also some game logic such as lowercasing letters should be a default on the API, even though right now it is enforced by the discord bot client.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

I did not have any specific task that was tremendously more difficult or easier than the other, but when implementing the bot I had to take into consideration many aspects of the project that had been previously dismissed. I had to add game logic, handle many different edge cases, and the bot also had to remember which discord account belonged to which API user, track the active game states etc. If this local/server-side dataflow comes out of sync, the bot could show wrong info or be unusable. The easier parts of the project were towards the beginning, like implementing the basic database models and the general tests for them, and these did not have to be modified at all later.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The pacing of the project was nice since it was a two period course, and it defnitely gave a solid base for a full-stack web project. It was nice that there were regular meetings during the course, and mid-term deadlines. This definitely helped a lot and I feel like if only lectures/course material was provided, it would have been more difficult to adapt it to different projects since there were a lot of them.

---

# Use of AI

**AI is forbidden in this section**
