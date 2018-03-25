# JWT
## create token with HS256 + public key (.pem)

`
require 'jwt'

payload = {"your":"payload"}

rsa_public = OpenSSL::PKey.read(File.read(File.join('/root', 'public.pem')))

token = JWT.encode payload, rsa_public.to_s, 'HS256'

puts token

decoded_token = JWT.decode token, rsa_public.to_s, true, { algorithm: 'HS256' }

# Array
# [
#   {"data"=>"test"}, # payload
#   {"alg"=>"HS256"} # header
# ]
puts decoded_token
`
