# S-Expression Representation for Yesod files/packets

## Preamble (fixed format, 

(preamble
   magic-number                                                ; 16 byte GUID 
   byte-order                                                  ; 1 byte enum (defined below)
   :yesod-version
     (yesod-build-guid yesod-build-branch yesod-build-status   ; 16 byte GUID , 16 byte GUID, 1 byte enum (defined below) 
      yesod-major-version yesod-minor-version yesod-revision yesod-subrevision)) ; 4 bytes, 2 bytes, 2 bytes, 1 byte
      
      
### Byte-order enumeration

0x00 = little endian, 0xA0 = big endian, 0xF0 = mixed

### build status enumeration
