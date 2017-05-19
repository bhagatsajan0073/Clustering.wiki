## OneHotEncoding Python Code

>      categorical_variables = []
>      for feat_name, feat_type in zip(train_data.column_names(), train_data.column_types()):
>           if feat_type == str:
>               categorical_variables.append(feat_name)

>      for feature in categorical_variables:
>          cab_data_one_hot_encoded = train_data[feature].apply(lambda x: {x: 1})
>          cab_data_unpacked = cab_data_one_hot_encoded.unpack(column_name_prefix=feature)
>          # Change None's to 0's
>          for column in cab_data_unpacked.column_names():
>              cab_data_unpacked[column] = cab_data_unpacked[column].fillna(0)
>
>       train_data.remove_column(feature)
>       train_data.add_columns(cab_data_unpacked)