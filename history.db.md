One of the central features of the latent explorer is keeping track of where you've explored previously. This serves as a jumping off point, for re-running a session with different seeds and to record which pairs of images are compatible for a Latent Space Walk.

sqlite3 is included in python 3.9 and can be used to read and write to a database file. Within the database will be three tables:
1. Sessions - each set of configurations will have a unique UUID4 stored in the table along with all the config settings.
2. States - each time the explore button is pressed, a snapshot of the app state will be taken and recorded against a UUID4
3. Spaces - the returned set of latents from each state

To demonstrate the functionality of the Latent Exploration, the History.db will come pre-populated with examples which can be used as test scripts to confirm the program is performing correctly after adding additional code.