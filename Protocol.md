# Updating

Basically when a client wants to update his pepe list it has to subscribe
to the following channels:
`pepenet_pepes_update`
`pepenet_pepes_update_control`

1)
Then it should upload all its pepe hashes from the the file `known_pepes.db`
to the `pepenet_pepes_update` channel, when it has finished the uploading
phase 2 will commence.

2)
The other clients should receive the messages from the updating client.
An observing client should **NOT** respond until it receives the
'updating_finished' control code through 'pepenet_pepes_update_control`
channel.
When an observing client receives the 'updating_finished' control code
it should gather all the uploaded hashes from the client,
compare them with its local hashes,
save the new ones and sending back the difference between its local hashes and
the received ones.

This method allows for a differential update which should reduce the flood
in the channel

