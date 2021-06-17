# Skalver: Roadmap

*Note: This wiki page is under construction, links to project boards are missing.*
While I would love to set reasonable estimates for *when* features can be added, 
Skalver still remains a bit of a hobby project and I cannot set aside the time to 
commit to it. The following roadmap is subject to change. The following features 
are planned for "when it's done", and and ordered according to their priority, 
highest first.

---

## Markdown features: links and tags

Being able to write links between documents and give them tags for sorting purposes 
is pretty much the alpha and omega of Skalver's functionality. The actual parser 
engine thing can be found here:
- [skalver-mdparser](https://github.com/oxifinch/skalver-mdparser)
- [Parser Features Project Board](https://github.com/oxifinch/skalver-mdparser/projects/1)

## Basic account management features
[Account Features Project Board](https://github.com/oxifinch/skalver/projects/7)  
As it currently stands, users can register with a username and encrypted password,
but signing up with an email address would be preferable. Users should also be able
to change their passwords, recover them using their email, and of course, delete 
their account. 

This is prioritized lower than the parser features as Skalver has yet to be published,
and so there is no urgent need to really focus on these features, but they should be
properly implemented and tested soon enough as they are essential to the finished 
product.  


## Pages: About & feedback
[Pages Project Board](https://github.com/oxifinch/skalver/projects/8)  
There are placeholder links on the dashboard and login/register pages that should 
redirect the user to an about page that tells them about Skalver, what it is and is
not, and any known issues they should be aware about at the current stage of development.

Once a proper email service has also been implemented, users should be able to send 
feedback to a dedicated developer email account(or something like that).  
