Welcome to the ABSA-TensorFlow wiki!

Link to the Virtual Machine : https://mega.nz/#!0jQSRQyS!cADO4Nzx-JGxs_eEnDBibt8Xvd9FX1-0ZLKbZJmJTW4

# Goal structure for json objects

    {  
        "type": "photo",  
        "post_id": "xxx",  
        "post_message": "Lorem ipsum",
        "post_published": "01.05.2016 01:24",
        "post_message_POS_tagged": "",
        "post_message_parsed": "",
        "noun_phrases": [],
        "entities": [],
        "opinion": [
                (entity, aspect, sentiment),  
                (entity, aspect, sentiment),  
                (entity, aspect, sentiment)  
        ]  
    }  