160323:
Till 852.x och 852.z hör diskussionen om vi ska ha en intern anmärkning eller inte. Det finns en hel del anmärkningar i stil med katalogisatörens signatur och datum (NB) vilket kanske inte är intressant att visa upp, men även en del kring placering, skick, etc. Förslag: Antingen uteslut x eller integrera x med bf2:note och gör den offentlig.

###

https://github.com/libris/whelk-core/blob/develop/src/main/resources/ext/marcframe.json

"599": {
  "TOOO:i1": {},
  "$a": {"aboutEntity": "?record", "addProperty": "technicalNote"}
},

"852": {
      "aboutType": "HeldMaterial",
      "addLink": "offers",
      "embedded": true,
      "resourceType": "Offer",
      "TODO:i1": {},
      "FIXME:i2": {
        "property": "shelfOrder"
      },
      "$2": {"property": "sourceOfClassificationOrShelfMarkScheme"},
      "$3": {"property": "materialsSpecified"},
      "$8": {"property": "sequenceNumber"},
      "$a": {"property": "location"},
      "$b": {
        "addLink": "heldBy",
        "resourceType": "Organization",
        "property": "notation",
        "TODO": "move to about-resource and auto-repeat here",
        "NOTE": "libris deviates from standard (sublocationOrCollection)"
      },
      "$c": {"addProperty": "shelfLocation"},
      "$d": {"addProperty": "formerShelfLocation"},
      "$e": {"addProperty": "address"},
      "$f": {"addProperty": "codedLocationQualifier"},
      "$g": {"addProperty": "nonCodedLocationQualifier"},
      "$h": {
        "property": "classificationPart",
        "TODO:property": "shelfMark? only for HeldItem?",
        "NOTE": "libris deviates from standard (used for all kinds of shelfControlNumber?)"
      },
      "$i": {
        "addProperty": "availability",
        "TODO:property": "change to copyNote?",
        "NOTE": "deviates from standard (itemPart)?",
        "TODO": "optional controlled values (see websearch holdings interface)"
      },
      "$j": {"property": "shelfControlNumber"},
      "$k": {"addProperty": "callNumberPrefix"},
      "$l": {"property": "shelfLabel"},
      "$m": {"addProperty": "callNumberSuffix"},
      "$n": {"property": "countryCode"},
      "$p": {"property": "pieceDesignation"},
      "$q": {"property": "itemCondition"},
      "$s": {"addProperty": "copyrightArticleFeeCode"},
      "$t": {"property": "copyNumber"},
      "$u": {"addProperty": "url"},
      "$x": {"addProperty": "cataloguersNote"},
      "$z": {
        "addProperty": "copyNote",
        "TODO:property": "change to comment?"
      },
      "_spec": [
        {
          "source": {"852": {
            "ind1": " ",
            "ind2": " ",
            "subfields": [{"b": "H"}, {"c": "MAG"}, {"j": "65.465"}, {"t": "1"}]
          }},
          "result": {
            "about": {
              "@type": "HeldMaterial",
              "offers": [
                {
                  "@type": "Offer",
                  "copyNumber": "1",
                  "heldBy": [{"@type": "Organization", "notation": "H"}],
                  "shelfControlNumber": "65.465",
                  "shelfLocation": ["MAG"]
                }
              ]
            }
          }
        }
      ]
    },


"856": {
      "addLink": true,
      "embedded": true,
      "TODO:i1": {
        "0": "mailto:",
        "1": "ftp:",
        "2": "telnet:",
        "3": "tel:",
        "4": "http:",
        "7": "$2"
      },
      "i1": {
        "marcDefault": "4"
      },
      "match-i2": {
        "0": {"addLink": "associatedMedia", "resourceType": "MediaObject"},
        "1": {"addLink": "alternateFormat", "resourceType": "Electronic"},
        "2": {"addLink": "isPrimaryTopicOf", "resourceType": "Document"},
        "8": {"addLink": "relation", "resourceType": "Document"}
      },
      "TODO?": {
        "if $x=digipic or $y=bild": {"addLink": "depiction"},
        "if $z=Wikipedia|IMDB": {"addLink": "isPrimaryTopicOf"}
      },
      "$3": {"property": "description"},
      "$u": {"property": "@id"},
      "$x": {
        "addProperty": "cataloguersNote", "uriTemplate": "{+_}"
      },
      "$y": {"property": "altLabel"},
      "$z": {"addProperty": "copyNote"},
      "_spec": [
        {
          "source": {"856": {"ind1": "4", "ind2": "2", "subfields": [{"u": "http://example.org/review"}]}},
          "result": {"about": {
            "isPrimaryTopicOf": [{"@type": "Document", "@id": "http://example.org/review"}]
          }}
        },
        {
          "source": {"856": {"ind1": "4", "ind2": "0", "subfields": [{"u": "http://example.com/doc.pdf"}]}},
          "result": {"about": {
            "associatedMedia": [{"@type": "MediaObject", "@id": "http://example.com/doc.pdf"}]
          }}
        },
        {
          "source": [
            {"856": {"ind1": "4", "ind2": "0", "subfields": [{"u": "http://example.com/doc.pdf"}]}},
            {"856": {"ind1": "4", "ind2": "2", "subfields": [{"u": "http://example.org/page"}]}}
          ],
          "result": {"about": {
            "associatedMedia": [{"@type": "MediaObject", "@id": "http://example.com/doc.pdf"}],
            "isPrimaryTopicOf": [{"@type": "Document", "@id": "http://example.org/page"}]
          }}
        }
      ]
    },
