public void persist(Object object);

Make a transient instance persistent. This operation cascades to associated instances if the association is mapped with cascade="persist"

public Serializable save(Object object);
Persist the given transient instance, first assigning a generated identifier. (Or using the current value of the identifier property if the assigned generator is used.) This operation cascades to associated instances if the association is mapped with cascade="save-update"

	