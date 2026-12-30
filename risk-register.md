# Risk Register Report

Caleb Paris \| Google Cybersecurity Certificate scenario lab

## Operational Environment

The bank is located in a coastal area with low crime rates. Many people and systems handle the bank's data: 100 on-premise employees and 20 remote employees. The customer base of the bank includes 2,000 individual accounts and 200 commercial accounts. The bank's services are marketed by a professional sports team and ten local businesses in the community. There are strict financial regulations that require the bank to secure their data and funds, like having enough cash available each day to meet Federal Reserve requirements.

## Risk Register

Asset: Funds. Likelihood and severity are scored from 1 to 3. Priority = likelihood x severity.

| **Risk**                  | **Description**                                               | **Likelihood** | **Severity** | **Priority** |
|---------------------------|---------------------------------------------------------------|----------------|--------------|--------------|
| Business email compromise | An employee is tricked into sharing confidential information. | 2              | 2            | 4            |
| Compromised user database | Customer data is poorly encrypted.                            | 3              | 3            | 9            |
| Financial records leak    | A database server of backed up data is publicly accessible.   | 3              | 3            | 9            |
| Theft                     | The bank's safe is left unlocked.                             | 1              | 3            | 3            |
| Supply chain disruption   | Delivery delays due to natural disasters.                     | 1              | 1            | 1            |

## Analysis

Working with other businesses may increase the chance of assets being compromised as it creates more opportunities to exploit vulnerabilities. Business is most likely being done off site, so intercepting or getting information would be easier than, let's say, theft, since the safe is on site and in a low crime rate area.
