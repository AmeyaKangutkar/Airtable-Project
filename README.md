# Airtable-Project
Airtable script snippet for tiered commissions


// Airtable scripting: Lookup and apply correct commission tier per sale for custom agent tiers

let salesTable = base.getTable("Sales Records");
let tiersTable = base.getTable("Agent Commission Tiers");

let salesQuery = await salesTable.selectRecordsAsync({fields: ["Agent", "Sale Amount", "Applicable Tier", "Commission Rate"]});
let tiersQuery = await tiersTable.selectRecordsAsync({fields: ["Agent", "Min Sales", "Max Sales", "Commission Rate", "Tier Name"]});

for (let saleRecord of salesQuery.records) {
    let saleAmount = saleRecord.getCellValue("Sale Amount");
    let agent = saleRecord.getCellValue("Agent");

    if (!agent || saleAmount === null) continue;

    let agentId = agent[0].id;

    // Find all tiers for this agent
    let agentTiers = tiersQuery.records.filter(tier => tier.getCellValue("Agent")?.[0].id === agentId);

    // Find tier where Min Sales <= saleAmount <= Max Sales
    let applicableTier = null;
    for (let tier of agentTiers) {
        let min = tier.getCellValue("Min Sales");
        let max = tier.getCellValue("Max Sales");

        if ((min === null || saleAmount >= min) && (max === null || saleAmount <= max)) {
            applicableTier = tier;
            break;
        }
    }

    if (applicableTier) {
        let tierName = applicableTier.getCellValue("Tier Name");
        let commissionRate = applicableTier.getCellValue("Commission Rate");

        // Update Sales Record with Tier Name and Commission Rate
        await salesTable.updateRecordAsync(saleRecord, {
            "Applicable Tier": tierName,
            "Commission Rate": commissionRate
        });
    }
}
output.text("Applicable tiers assigned and commission rates updated.");

