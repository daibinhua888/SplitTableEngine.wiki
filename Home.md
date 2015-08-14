Welcome to the SplitTableEngine wiki!


Usage:

    public static SplitTable CreateMessageConditionDAO(string connectionString)
        {
            return new SplitTable(TableConfigFactory.CreateTableDescriptor(connectionString, "MessageConditions", MessageExtentions.CalculateMessageConditionContentTableNameByMessageStatus, MessageExtentions.MessageConditionCompareASC, MessageExtentions.MessageConditionCompareDESC));
        }

    public List<Core.MessageConditionInfo> GetEarliestNPendindingConditions(int maxRecords)
        {
            string whereSql = string.Format("ConditionStatus={0}", (int)MessageConditionStatus.Pending);
            var lst = this.messageConditionTableDAO.SelectTopN(maxRecords, whereSql, "UpdatedOn ASC", SelectOption.READPAST).ToMessageConditions();

            return lst;
        }