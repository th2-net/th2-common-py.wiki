#### Overview
If you need an easy way to create instances of the `Message` class or the `RootMessagFilter` class, you can use special functions from th2-common.

#### 1. Convert a dictionary into `Message` class
 - If the message that you want to create does not have nested collections inside it, then you just should call the `create_message` function with the following arguments:
   * `fields` is a required argument. It is a `dict` that describes the structure of your message.
   * `session_alias` is an optional argument.
   * `message_type` is an optional argument.

   For example:
   ``` python
   my_message_fields = {'Field1': '1',
                        'Field2': '2',
                        'Field3': '3',
                        'Field4': '4',
                        }

   my_message = create_message(message_type='SomeType',
                               session_alias='SomeAlias',
                               fields=my_message_fields
                               ) # my_message is Message class instance now
   ```

 - If the message that you want to create have nested messages inside it, but you don't need to specify their `message_type` or `session_alias`, then just specify the structure of fields of your nested message as a `dict` value. You can describe complex structures including nested dictionaries and lists of dictionaries. Remember, that every `dict` value will be converted into a `Message` class instance.

   For example:
   ``` python
   inner_message = {'InnerMessageField1': 'A',
                    'InnerMessageField2': [
                                           {'Field1': '1',
                                            'Field2': '2',
                                           },
                                           {
                                            'Field1': '1',
                                            'Field2': '2',
                                           },
                                          ]
                    }
   
   my_message_fields = {'Field1': '1',
                        'Field2': '2',
                        'Field3': '3',
                        'Field4': '4',
                        'InnerMessage': inner_message,
                        }

   my_message = create_message(message_type='SomeType',
                               session_alias='SomeAlias',
                               fields=my_message_fields
                               ) # my_message is Message class instance now
   ```
 - If the message that you want to create have nested messages inside it inside it and you need to specify their `message_type` or `session_alias`, then firstly, you should convert your nested message using `convert_message_value` function with the following arguments:
   * First positional argument is actually a `dict` with your message fields structure.
   * `session_alias` is an optional argument.
   * `message_type` is an optional argument.
   The next step you have to call the `create_message` function with your outer message fields dictionary as `fields` argument.

   For example:
   ``` python
   inner_message = {'InnerMessageField1': 'A',
                    'InnerMessageField2': 'B'
                    }
   
   inner_message = convert_message_value(fields=inner_message,
                                         message_type='InnerMessageType'
                                         )
   
   my_message_fields = {'Field1': '1',
                        'Field2': '2',
                        'Field3': '3',
                        'Field4': '4',
                        'InnerMessage': inner_message,
                        }

   my_message = create_message(message_type='SomeType',
                               session_alias='SomeAlias',
                               fields=my_message_fields
                               ) # my_message is Message class instance now
   ```
   
   If your `inner_message` has nested list of messages in it and you need to specify `message_type` or `session_alias` for each, you should call the `create_message` function for each message in a list. You can use Python list generator. 

   For example:
   ``` python
   inner_message = {'InnerMessageList': [
                                        {'field1': '01',
                                         'field2': '02'},

                                        {'field1': '01',
                                         'field2': '02'},
                                        ] 
                    }
   
   inner_message = [convert_message_value(value, message_type='InnerMessagesType')
                    for value in inner_message['InnerMessageList']
                   ]
   
   my_message_fields = {'Field1': '1',
                        'Field2': '2',
                        'Field3': '3',
                        'Field4': '4',
                        'InnerMessage': inner_message,
                        }

   my_message = create_message(message_type='SomeType',
                               session_alias='SomeAlias',
                               fields=my_message_fields
                               ) # my_message is Message class instance now
   ```
#### 2. Convert a dictionary into `RootMessageFilter` class