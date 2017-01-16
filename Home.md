/// <summary>
        /// Sets the object property.
        /// This version does not support neast object
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="resultObject">The result object.</param>
        /// <param name="key">The key.</param>
        /// <param name="value">The value.</param>
        private void SetObjectProperty<T>(T resultObject, string key, string value)
        {
            var fields = typeof(T).GetFields(System.Reflection.BindingFlags.Public | System.Reflection.BindingFlags.Instance);
            if (fields.Any(x => x.Name.Equals(key, StringComparison.InvariantCultureIgnoreCase)))
            {
                var field = fields.First(x => x.Name.Equals(key, StringComparison.InvariantCultureIgnoreCase));
                if (field.FieldType != typeof(Object))
                {
                    field.SetValue(resultObject, Convert.ChangeType(value, field.FieldType));
                }
            }
            else
            {
                DescriptionAttribute description;
                foreach (var f in fields)
                {
                    description =  (DescriptionAttribute)Attribute.GetCustomAttribute(f, typeof(DescriptionAttribute), false);
                    if(description != null && description.Description.Equals(key, StringComparison.InvariantCultureIgnoreCase))
                    {
                        if (f.FieldType != typeof(Object))
                        {
                            f.SetValue(resultObject, Convert.ChangeType(value, f.FieldType));
                            break;
                        }
                    }
                }
            }
        }
