### Skill
* Method: findAll()
  * HTTP Method: GET
  * Endpoint: ${context}/skill
* Method: findByName(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skill/name/${name}
* Method: findById(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skill/${id}  
* Method: findAllActive() 
  * HTTP Method: GET
  * Endpoint: ${context}/skill/active
* Method: save() 
  * HTTP Method: POST
  * Endpoint: ${context}/skill
* Method: create(skill) 
  * HTTP Method: POST
  * Endpoint: ${context}/skill
* Method: updateByName(name) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skill/name/${name}
* Method: updateById(id) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skill/${id}
* Method: delete(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/${id}
* Method: delete(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/name/${name}
* Method: deactivateBySkillName(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/name/${name}
* Method: deactivateBySkillId(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/${id}

### Skill Type
* Method: findAll()
  * HTTP Method: GET
  * Endpoint: ${context}/skillType
* Method: findByName(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/name/${name}
* Method: findById(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/${id}  
* Method: findAllActive() 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/active
* Method: findSkill(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/name/${name}
* Method: findSkill(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/${id}
* Method: save() 
  * HTTP Method: POST
  * Endpoint: ${context}/skillType
* Method: create(skillType) 
  * HTTP Method: POST
  * Endpoint: ${context}/skillType
* Method: update(skillType, name) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/name/${name}
* Method: update(skillType, id) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/${id}
* Method: updateByName(name) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/name/${name}
* Method: updateById(id) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/${id}
* Method: updateSkills(skillTypeName, skillName) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/name/${skillTypeName}/skill/name/${skillName}
* Method: updateSkills(skillTypeId, skillId) 
  * HTTP Method: PUT
  * Endpoint: ${context}/${skillTypeId}/skill/${skillId}
* Method: delete(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skilltype/${id}
* Method: delete(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skilltype/${name}