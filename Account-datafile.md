Account information |  ... 
-- | --
Account	User_ID | String
Server	World_ID | Integer
Account status	Account_Status(ParamStatus) | String
  
Character information | ...
-- | --
Name | Char_ID : String
Face | Char_Face(ParamFace) : Integer
Hair |Char_Hair(ParamHair) : Integer
Special name |Char_SpecialName : Integer
Tribe |Char_Tribe(ParamTribe) : String
Trimurti |Char_Trimurti(ParamTrimurti) : String
World |Char_World : Integer
Guild ID |Guild_ID : Integer
Guild Name |Guild_Name : String
Disciple ID |Disciple_ID : Integer
  
Position information | ...
-- | --	
Current Zone | Zone_Name : String
Regen Zone | Zone_Name : String
Save Zone | Zone_Name : String
Current Coordinate | Char_CoordinateCurrent(ParamX, ParamY) : Integer
Regen Coordinate | Char_CoordinateRegen(ParamX, ParamY) : Integer
Save Coordinate	| Char_CoordinateSave(ParamX, ParamY) : Integer
  
Basic information | ...
-- | --
Level | User_Level : Integer
Skill Points | Char_SkillPoints : Integer
Karma Points | Char_KarmaPoints : Integer
Pranas Points | Char_PranaPoints : Integer
Master Points | Char_MasterPoints : Integer
Class | Char_Class(ParamClass1, ParamClass2) : Integer
HP | Char_HP : Integer
TP | Char_TP : Integer
Char | ...
  	
GM information | ...
-- | --
Char Blocked | Char_status_blocked : Boolean
Invisible | Char_status_invisible : Boolean
Chat Blocked | Char_status_chatblocked : Boolean
Reserved | Char_status_reserved1 : Boolean
Reserved | Char_status_reserved2 : Boolean
Reserved | Char_status_reserved3 : Boolean
Reserved | Char_status_reserved4 : Boolean
Reserved | Char_status_reserved5 : Boolean
  
Chakra information | ...
-- | --	
Muscle Chakra | Char_ChakraMuscle : Integer
Nerve Chakra | Char_ChakraNerve : Integer
Heart Chakra | Char_ChakraHeart : Integer
Mental Chakra | Char_ChakraMental : Integer
Remain Chakra Points | Char_ChakraRemain : Integer
  
Money information | ...	
-- | --
Inventory | Char_RupiahInventory : Integer
Cargo | Char_RupiahCargo : Integer
  
Lock information | ...
-- | --	
Lock | Char_Status_ItemsLock : Boolean
Pin password | Char_Status_ItemsPin : Integer
  
Product information | ...
-- | --	
Type | ...
Level | ...
Experience | ...
Count | ...
  
Equipments | ...
-- | --
Equip Part | Item Name
Helmet |Char_Equip_Head(EquipmentData [ ] ) : String
Left ear | Char_Equip_EarLeft(EquipmentData [ ] ) : String
Right ear | Char_Equip_EarRight(EquipmentData [ ] ) : String
Neck | Char_Equip_Neck(EquipmentData [ ] ) : String
Armor | Char_Equip_Armor(EquipmentData [ ] ) : String
Belt | Char_Equip_Belt(EquipmentData [ ] ) : String
Weapon | Char_Equip_Weapon(EquipmentData [ ] ) : String
Shield | Char_Equip_Shield(EquipmentData [ ] ) : String
Left arm | Char_Equip_ArmLeft(EquipmentData [ ] ) : String
Right arm | Char_Equip_ArmRight(EquipmentData [ ] ) : String
Left ring | Char_Equip_RingLeft(EquipmentData [ ] ) : String
Right ring | Char_Equip_RingRight(EquipmentData [ ] ) : String
Shoes | Char_Equip_Shoes(EquipmentData [ ] ) : String
Gloves | Char_Equip_Gloves(EquipmentData [ ] ) : String
Pants | Char_Equip_Pants(EquipmentData [ ] ) : String
Inventory bag | Char_Equip_InventoryBag(EquipmentData [ ] ) : String
Index | Item_ID : Integer
Count | Count(Value1, Value2) : Integer
Durability | Durability(Value1, Value2) : Integer
Refine Level | Item_RefineLevel() : Integer
Option ItemID | ...
Tri Option | Char_Equip_TriOption(Param1, Value1, Param2, Value2) : Integer
Sub Refined | ...	
Add Item | ...
Remove Item | ...
Items list | ...
  
Memory Maiden Events | ...	
-- | --
ID | Name	
10388 | Memory Maiden Mandara
10389 |	Memory Maiden Shambala
10390 |	Memory Maiden Jina
10391 |	Memory Maiden Exilio
10392 |	Vishnites Memory Maiden
10393 |	Brahman Memory Maiden
10394 |	Shivan Memory Maiden