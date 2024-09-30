- Problem 1: I think our firewall rules are too laid back, due to the time constraints and frankly the lack of an attacker simulation on our network we don't feel the need to do more to tighten the security of connections between our VMs 

- Solution 1: I think that a good way to remedy this would be to set up an Action All deny on the network firewalls to deny all traffic, then add in the traffic that we require, this way it would only allow the network traffic that we want instead of just allowing all traffic by default

- Problem 2: A lot of our services just allow ssh in general, this is insecure as all it takes is a single password to gain access to the systems

- Solution 2: I think I could add 2FA to all of the ssh sessions on my network to make them more secure, this way regardless whether a password gets cracked, it wouldnt really matter all that much because they would need my 2FA codes anyways.

- Problem 3: The database seems insecure, placing it on the same network as workstations seems like a liability as those workstations can be hijacked at any point

- Solution 3: Place the database servers on their own network to allow for better network segmentation, this would allow for its own firewall rule and create an easier environment to secure from the rest of our networks